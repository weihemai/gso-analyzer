                        continue;
                    }

                    rec = raw[k];

                    if (!rec || typeof rec !== "object") {
                        continue;
                    }

                    id = digitsOnly(k);
                    cur = NBs[id];

                    if (id === "" || !cur) {
                        unmatched++;
                        continue;
                    }

                    matched++;

                    oldTimeline = rec.nb_number_gcts_timeline || rec.nb_gcts_timeline || null;

                    if (!cur.nb_number_gcts_timeline) {
                        cur.nb_number_gcts_timeline = {};
                    }

                    if (oldTimeline && typeof oldTimeline === "object") {
                        for (dateKey in oldTimeline) {
                            if (oldTimeline.hasOwnProperty(dateKey) && /^\d{4}-\d{2}-\d{2}$/.test(dateKey)) {
                                val = parseInt(oldTimeline[dateKey], 10);

                                if (isNaN(val) || val < 0) {
                                    continue;
                                }

                                if (typeof cur.nb_number_gcts_timeline[dateKey] === "undefined") {
                                    cur.nb_number_gcts_timeline[dateKey] = val;
                                    added++;
                                }
                            }
                        }
                    } else if (typeof cur.nb_number_gcts_timeline[todayKey] === "undefined" && parseInt(rec.nb_number_gcts, 10) > 0) {
                        val = parseInt(rec.nb_number_gcts, 10);
                        cur.nb_number_gcts_timeline[todayKey] = val;
                        added++;
                        log("Imported snapshot for " + id + " => " + val + " (dated " + todayKey + ", old file had no timeline).", "info");
                    }

                    if (!(parseInt(cur.nb_number_gcts, 10) > 0)) {
                        best = latestTimelineValue(cur);

                        if (best > 0) {
                            cur.nb_number_gcts = best;
                            gctsSet++;
                        }
                    }
                }

                saveData();
                renderTable();

                log("Timeline import finished: " + matched + " matched, " + unmatched + " unmatched, " + added + " date(s) added, " + gctsSet + " GCTS max filled from timeline.", "ok");

                if (unmatched > 0) {
                    log(unmatched + " record(s) in the imported file had no matching NB in the current data.", "warn");
                }
            } catch (e) {
                log("Timeline import failed: " + e.message, "err");
            }
        }

        function startFullScan() {
            var ids = [];
            var skipped = [];
            var k, nb;

            if (isScanning || isSyncing) {
                return;
            }

            for (k in NBs) {
                if (NBs.hasOwnProperty(k)) {
                    nb = NBs[k];

                    if (hasActiveScope(nb) || !(parseInt(nb.nb_number_gcts, 10) > 0)) {
                        ids.push(k);
                    } else {
                        skipped.push(k);
                    }
                }
            }

            if (ids.length === 0) {
                alert("No NB to scan (no active scope and no NB with unknown GCTS).");
                return;
            }

            if (skipped.length > 0) {
                log("Skipping " + skipped.length + " inactive NB(s) with known GCTS (no active scope): " + skipped.join(", "), "warn");
            }

            ids.sort();
            updatedThisSession = {};

            isScanning = true;
            shouldStop = false;
            scanIds = ids;
            scanIndex = 0;
            currentScan = null;

            setBusyUI(true, false);

            log("Scan started for " + ids.length + " NB(s).", "ok");
            updateStatus("Scanning...");

            setTimeout(scanTick, 10);
        }

        function stopScan() {
            if (!isScanning) {
                return;
            }

            shouldStop = true;
            log("Stop requested.", "warn");
        }

        function scanTick() {
            if (!isScanning) {
                return;
            }

            if (shouldStop) {
                finishScan("Stopped by user");
                return;
            }

            if (currentScan === null) {
                while (scanIndex < scanIds.length && !NBs[scanIds[scanIndex]]) {
                    scanIndex++;
                }

                if (scanIndex >= scanIds.length) {
                    finishScan("Scan finished");
                    return;
                }

                var sid = scanIds[scanIndex];
                var snb = NBs[sid];
                var sStart = parseInt(snb.nb_number_gcts, 10) || 0;
                var sStep = parseInt(config.step, 10) || 2000;

                currentScan = {
                    id: sid,
                    min: sStart,
                    max: sStart + sStep,
                    startMin: sStart,
                    startCeil: sStart + sStep,
                    extensions: 0,
                    probedTop: false,
                    retries: 0
                };

                log(
                    "Scanning NB " + sid +
                    " from " + currentScan.min +
                    " to " + currentScan.max,
                    "info"
                );
            }

            var s = currentScan;
            var nb = NBs[s.id];

            if (!nb) {
                log("NB " + s.id + " removed during scan. Skipping.", "warn");
                currentScan = null;
                scanIndex++;
                setTimeout(scanTick, 10);
                return;
            }

            if ((s.max - s.min) <= parseInt(config.threshold, 10)) {
                if (s.min > s.startMin && !s.probedTop && s.extensions < 10) {
                    s.probedTop = true;

                    try {
                        var probe = checkUrl(s.id, s.min + 1);

                        if (probe.exists) {
                            s.extensions++;
                            s.min = s.min + 1;
                            s.startCeil = s.min;
                            s.max = s.min + (parseInt(config.step, 10) || 2000);
                            s.probedTop = false;

                            log(
                                "Upper boundary reached for " + s.id +
                                " - extending scan to " + s.max,
                                "warn"
                            );
                        }
                    } catch (pe) {
                        log("Boundary probe failed for " + s.id + "-" + (s.min + 1) + ": " + pe.message, "warn");
                    }

                    setTimeout(scanTick, 10);
                    return;
                }

                if (nb.nb_number_gcts !== s.min) {
                    updateNbGctsWithTimeline(nb, s.min);

                    updatedThisSession[s.id] = true;

                    log(
                        "Updated " + s.id +
                        " => " + s.min +
                        " and added timeline entry for " + getDateStamp(),
                        "ok"
                    );

                    saveData();
                } else {
                    addTimelineEntry(nb, getDateStamp(), s.min);

                    log(
                        "No change for " + s.id +
                        " (" + s.min + ") - timeline entry recorded for " + getDateStamp(),
                        "info"
                    );

                    saveData();
                }

                renderTable();

                if (selectedId === s.id) {
                    loadSelectedToForm(s.id);
                }

                currentScan = null;
                scanIndex++;

                setTimeout(scanTick, 10);

                return;
            }

            var mid = s.min + Math.floor((s.max - s.min) / 2);
            var res;

            try {
                res = checkUrl(s.id, mid);

                if (res.exists) {
                    s.min = mid;
                } else {
                    s.max = mid;
                }

                s.retries = 0;
            } catch (e) {
                s.retries++;

                if (s.retries < 3) {
                    log("HTTP error for " + s.id + "-" + mid + ", retry " + s.retries + "/3: " + e.message, "warn");

                    setTimeout(scanTick, 2000 * s.retries);
                    return;
                }

                log("HTTP error for " + s.id + "-" + mid + " after 3 retries - skipping NB: " + e.message, "err");

                currentScan = null;
                scanIndex++;

                setTimeout(scanTick, 10);

                return;
            }

            updateStatus(
                "Scanning " + s.id +
                " | range " + s.min +
                "..." + s.max +
                " | item " + (scanIndex + 1) +
                "/" + scanIds.length
            );

            setTimeout(scanTick, 10);
        }

        function finishScan(msg) {
            isScanning = false;
            shouldStop = false;
            currentScan = null;

            setBusyUI(false, isSyncing);

            updateStatus(msg);
            log(msg, "ok");

            saveData();
        }

        function decodeEntities(s) {
            s = String(s);

            s = s.replace(/&nbsp;/gi, " ");
            s = s.replace(/&amp;/gi, "&");
            s = s.replace(/&quot;/gi, "\"");
            s = s.replace(/&#0?39;|&apos;|&rsquo;|&lsquo;/gi, "'");
            s = s.replace(/&lt;/gi, "<");
            s = s.replace(/&gt;/gi, ">");
            s = s.replace(/&mdash;/gi, "\u2014");
            s = s.replace(/&ndash;/gi, "\u2013");
            s = s.replace(/&hyphen;/gi, "-");

            return s;
        }

        function htmlToLines(html) {
            var t = String(html);

            t = t.replace(/<script[\s\S]*?<\/script>/gi, " ");
            t = t.replace(/<style[\s\S]*?<\/style>/gi, " ");
            t = t.replace(/<[^>]*>/g, function(tag) {
                var tm = /\stitle="([^"]*)"/i.exec(tag);

                if (tm) {
                    var st = statusFromText((tm[1] || "").replace(/^null\s+/i, ""));

                    if (st) {
                        return " Status: " + st + " ";
                    }
                }

                return tag;
            });
            t = t.replace(/<\/?span[^>]*>/gi, " ");
            t = t.replace(/<[^>]*>/g, "\n");
            t = decodeEntities(t);

            var rawLines = t.split(/\r?\n/);
            var lines = [];
            var i, ln;

            for (i = 0; i < rawLines.length; i++) {
                ln = squash(rawLines[i]);

                if (ln) {
                    lines.push(ln);
                }
            }

            return lines;
        }

        function statusFromText(text) {
            var up = squash(String(text || "")).replace(/^null\s+/i, "").toUpperCase();
            var w;

            if (STATUS_WORDS.hasOwnProperty(up)) {
                return STATUS_WORDS[up];
            }

            for (w in STATUS_WORDS) {
                if (STATUS_WORDS.hasOwnProperty(w) && up.indexOf(w) === 0) {
                    return STATUS_WORDS[w];
                }
            }

            return "";
        }

        function scopeFromCardLine(line) {
            var up = String(line || "").toUpperCase();
            var i, lbl, rest;

            for (i = 0; i < REG_SCOPE_MAP.length; i++) {
                lbl = REG_SCOPE_MAP[i].label.toUpperCase();

                if (up === lbl) {
                    return { key: REG_SCOPE_MAP[i].key, status: "" };
                }

                if (up.indexOf(lbl) === 0) {
                    rest = trim(up.substring(lbl.length)).replace(/^[-\u2010\u2012\u2013\u2014:\s]+/, "");

                    if (rest !== "") {
                        return { key: REG_SCOPE_MAP[i].key, status: statusFromText(rest) || "unknown:" + rest.toLowerCase() };
                    }
                }
            }

            return null;
        }

        function parseRegisterPage(html, target) {
            var lines = htmlToLines(html);
            var out = {
                found: 0,
                pages: 0,
                entries: []
            };

            var foundRe = /Found\s+(\d+)\s+Results/i;
            var pagesRe = /for\s+(\d+)\s+Pages/i;
            var nameNbRe = /[-\u2013\u2014]\s*NB[\u2010\u2011-]\s?(\d{4,6})\s*$/;
            var nbOnlyRe = /^NB[\u2010\u2011-]\s?(\d{4,6})$/;

            var marks = [];
            var i, m;

            for (i = 0; i < lines.length; i++) {
                m = foundRe.exec(lines[i]);

                if (m) {
                    out.found = parseInt(m[1], 10) || 0;
                }

                m = pagesRe.exec(lines[i]);

                if (m) {
                    out.pages = parseInt(m[1], 10) || 0;
                }

                if (nameNbRe.test(lines[i]) || nbOnlyRe.test(lines[i])) {
                    marks.push(i);
                }
            }

            for (i = 0; i < marks.length; i++) {
                var idx = marks[i];
                var id = "";
                var fullname = "";
                var cardEnd = (i + 1 < marks.length) ? marks[i + 1] : lines.length;

                m = nameNbRe.exec(lines[idx]);

                if (m) {
                    id = m[1];
                    fullname = trim(lines[idx].substring(0, m.index)).replace(/^\d+[\.\)]\s+/, "");
                } else {
                    m = nbOnlyRe.exec(lines[idx]);

                    if (m) {
                        id = m[1];

                        if (idx > 0 && (i === 0 || idx - 1 > marks[i - 1])) {
                            var back = idx - 1;

                            while (back > 0 && /^[\u2010\u2011-\u2012\u2013\u2014-]+$/.test(lines[back])) {
                                back--;
                            }

                            fullname = lines[back];
                        }
                    }
                }

                if (!id) {
                    continue;
                }

                var entry = {
                    id: id,
                    fullname: fullname,
                    country: "",
                    scopes: {},
                    assumedStatus: false
                };

                var k;

                for (k = 0; k < SCOPE_KEYS.length; k++) {
                    entry.scopes[SCOPE_KEYS[k]] = { active: false, status: "" };
                }

                var j, line, sc, cardStatus = "", lastStatus = "";

                for (j = idx + 1; j < cardEnd; j++) {
                    line = lines[j];

                    if (!entry.country && COUNTRY_FULL_TO_ISO.hasOwnProperty(line.toUpperCase())) {
                        entry.country = COUNTRY_FULL_TO_ISO[line.toUpperCase()];
                        continue;
                    }

                    var stToken = statusFromText(line.replace(/^Status[\s:]*/i, ""));

                    if (stToken) {
                        lastStatus = stToken;

                        if (cardStatus === "") {
                            cardStatus = stToken;
                        }
                    }

                    sc = scopeFromCardLine(line);

                    if (sc && !entry.scopes[sc.key].active) {
                        entry.scopes[sc.key].active = true;
                        entry.scopes[sc.key].status = sc.status || lastStatus;
                    }
                }

                for (k = 0; k < SCOPE_KEYS.length; k++) {
                    if (entry.scopes[SCOPE_KEYS[k]].active && !entry.scopes[SCOPE_KEYS[k]].status) {
                        entry.scopes[SCOPE_KEYS[k]].status = cardStatus;
                    }
                }

                if (!cardStatus) {
                    var hasInline = false;

                    for (k = 0; k < SCOPE_KEYS.length; k++) {
                        if (entry.scopes[SCOPE_KEYS[k]].status) {
                            hasInline = true;
                        }
                    }

                    if (!hasInline) {
                        entry.assumedStatus = true;

                        for (k = 0; k < SCOPE_KEYS.length; k++) {
                            if (entry.scopes[SCOPE_KEYS[k]].active) {
                                entry.scopes[SCOPE_KEYS[k]].status = "notified";
                            }
                        }
                    }
                }

                if (config.verbose && entry.assumedStatus && i === 0) {
                    log("Register: no card-level status found in HTML - assuming 'notified'. Use 'Dump List HTML' to calibrate.", "warn");
                }

                out.entries.push(entry);
            }

            if (target) {
                var n, e;

                for (n = 0; n < out.entries.length; n++) {
                    e = out.entries[n];

                    if (target[e.id]) {
                        syncStateDups++;
                        log("Register anomaly: duplicate NB " + e.id + " ('" + e.fullname + "') - keeping first occurrence.", "warn");
                    } else {
                        target[e.id] = e;
                    }
                }
            }

            return out;
        }

        var syncStateDups = 0;

        function resetSyncDups() {
            syncStateDups = 0;
        }

        function startSync(manual) {
            if (isSyncing || isScanning) {
                if (manual) {
                    alert("Scan in progress - stop it first.");
                }

                return;
            }

=== END OF PART 05 — CONTINUES IN NEXT PART (this marker MUST be the last line of this chunk) ===
