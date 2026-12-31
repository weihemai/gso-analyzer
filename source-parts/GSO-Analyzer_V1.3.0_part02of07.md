                    stream.Charset = "unicode";
                }

                stream.Open();
                stream.LoadFromFile(path);

                var txt = stream.ReadText(-1);

                stream.Close();

                return txt;
            } catch (e) {
                var file = fso.OpenTextFile(path, 1, false, -2);
                var txt2 = file.ReadAll();

                file.Close();

                return txt2;
            }
        }

        function backupFile(path) {
            try {
                fso.CopyFile(path, path + ".bak", true);
            } catch (e) {
            }
        }

        function backupDatedDataFile() {
            try {
                if (fileExists(dataFile)) {
                    fso.CopyFile(dataFile, dataFile + ".bak-" + getDateStamp() + "-" + pad(new Date().getHours()) + pad(new Date().getMinutes()) + pad(new Date().getSeconds()), true);
                }
            } catch (e) {
                log("Dated backup failed: " + e.message, "warn");
            }
        }

        function writeTextFile(path, content) {
            var tmp = path + ".tmp";

            try {
                var stream = new ActiveXObject("ADODB.Stream");

                stream.Type = 2;
                stream.Charset = "utf-8";
                stream.Open();
                stream.WriteText(String(content));
                stream.Position = 0;
                stream.SaveToFile(tmp, 2);
                stream.Close();

                finalizeTmpFile(tmp, path);
            } catch (e) {
                writeTextFileFallback(path, content);
                log("ADODB.Stream unavailable (" + e.message + "); wrote " + path + " with the FileSystemObject writer instead." + zoneHint(), "warn");
            }
        }

        function cleanJsonText(txt) {
            txt = String(txt);

            if (txt.length > 0 && txt.charCodeAt(0) === 65279) {
                txt = txt.substring(1);
            }

            txt = txt.replace(/^\s+/, "");

            return txt;
        }

        function previewText(txt) {
            txt = String(txt);
            txt = txt.replace(/\r/g, "\\r");
            txt = txt.replace(/\n/g, "\\n");

            if (txt.length > 140) {
                txt = txt.substring(0, 140) + "...";
            }

            return txt;
        }

        function parseJsonSafe(txt) {
            txt = cleanJsonText(txt);

            try {
                if (typeof JSON !== "undefined" && JSON.parse) {
                    return JSON.parse(txt);
                }
            } catch (e1) {
            }

            try {
                return eval("(" + txt + ")");
            } catch (e2) {
                throw new Error(
                    "JSON parse failed: " + e2.message +
                    " | Preview: " + previewText(txt)
                );
            }
        }

        function stringifyJson(obj) {
            if (typeof JSON !== "undefined" && JSON.stringify) {
                return JSON.stringify(obj, null, 2);
            }

            return simpleStringify(obj, 0);
        }

        function simpleStringify(value, level) {
            var i, k, parts, indent, nextIndent;

            if (value === null) {
                return "null";
            }

            if (typeof value === "string") {
                return "\"" +
                    value
                        .replace(/\\/g, "\\\\")
                        .replace(/"/g, "\\\"")
                        .replace(/\r/g, "\\r")
                        .replace(/\n/g, "\\n")
                        .replace(/\t/g, "\\t") +
                    "\"";
            }

            if (typeof value === "number" || typeof value === "boolean") {
                return String(value);
            }

            indent = repeatStr("  ", level);
            nextIndent = repeatStr("  ", level + 1);

            if (isArray(value)) {
                parts = [];

                for (i = 0; i < value.length; i++) {
                    parts.push(nextIndent + simpleStringify(value[i], level + 1));
                }

                return "[\n" + parts.join(",\n") + "\n" + indent + "]";
            }

            parts = [];

            for (k in value) {
                if (value.hasOwnProperty(k)) {
                    parts.push(
                        nextIndent +
                        "\"" + k.replace(/\\/g, "\\\\").replace(/"/g, "\\\"") + "\": " +
                        simpleStringify(value[k], level + 1)
                    );
                }
            }

            return "{\n" + parts.join(",\n") + "\n" + indent + "}";
        }

        function isArray(v) {
            return Object.prototype.toString.call(v) === "[object Array]";
        }

        function repeatStr(s, count) {
            var out = "";

            while (count > 0) {
                out += s;
                count--;
            }

            return out;
        }

        function trim(s) {
            return String(s).replace(/^[\s\u00a0\u200e\u200f]+|[\s\u00a0\u200e\u200f]+$/g, "");
        }

        function squash(s) {
            return trim(String(s).replace(/[\u00a0\u200e\u200f]/g, " ").replace(/\s+/g, " "));
        }

        function countKeys(obj) {
            var c = 0;
            var k;

            for (k in obj) {
                if (obj.hasOwnProperty(k)) {
                    c++;
                }
            }

            return c;
        }

        function normalizeTimeline(timeline) {
            var clean = {};
            var k;
            var value;

            if (!timeline || typeof timeline !== "object") {
                return clean;
            }

            for (k in timeline) {
                if (timeline.hasOwnProperty(k)) {
                    if (/^\d{4}-\d{2}-\d{2}$/.test(k)) {
                        value = parseInt(timeline[k], 10);

                        if (!isNaN(value) && value >= 0) {
                            clean[k] = value;
                        }
                    }
                }
            }

            return clean;
        }

        function cloneTimeline(timeline) {
            var copy = {};
            var k;

            if (!timeline) {
                return copy;
            }

            for (k in timeline) {
                if (timeline.hasOwnProperty(k)) {
                    copy[k] = timeline[k];
                }
            }

            return copy;
        }

        function validStatus(s) {
            return STATUS_LABELS.hasOwnProperty(String(s).toLowerCase()) ? String(s).toLowerCase() : "";
        }

        function isoCountry(c) {
            var up = String(c || "").toUpperCase();

            if (COUNTRY_FULL_TO_ISO.hasOwnProperty(up)) {
                return COUNTRY_FULL_TO_ISO[up];
            }

            return up;
        }

        var AFFILIATION_RULES = [
            { group: "Government", words: ["MINISTRY", "GOVERNMENT", "AUTHORITY", "MOTABAQAH", "SAUDI SPECIALIZED"] },
            { group: "TUV Rheinland", words: ["TUV RHEINLAND", "TÜV RHEINLAND"] },
            { group: "TUV SUD", words: ["TUV SUD", "TUV SUED", "TÜV SÜD"] },
            { group: "TUV Austria", words: ["TUV AUSTRIA", "TÜV AUSTRIA"] },
            { group: "TUV NORD", words: ["TUV NORD", "TÜV NORD"] },
            { group: "TUV", words: ["TUV", "TÜV"] },
            { group: "DEKRA", words: ["DEKRA"] },
            { group: "Nemko", words: ["NEMKO"] },
            { group: "Intertek", words: ["INTERTEK"] },
            { group: "SGS", words: ["SGS"] },
            { group: "UL", words: ["UL", "UNDERWRITERS"] },
            { group: "Cotecna", words: ["COTECNA"] },
            { group: "Bureau Veritas", words: ["BUREAU VERITAS"] },
            { group: "Eurofins", words: ["EUROFINS"] },
            { group: "BSI", words: ["BSI", "BRITISH STANDARDS"] },
            { group: "IMQ", words: ["IMQ"] }
        ];

        function guessAffiliation(fullname) {
            var up = " " + squash(String(fullname || "")).toUpperCase() + " ";
            var i, j, needle;

            for (i = 0; i < AFFILIATION_RULES.length; i++) {
                for (j = 0; j < AFFILIATION_RULES[i].words.length; j++) {
                    needle = " " + AFFILIATION_RULES[i].words[j];

                    if (up.indexOf(needle) >= 0) {
                        return AFFILIATION_RULES[i].group;
                    }
                }
            }

            return "Independent";
        }

        function normalizeNB(id, obj) {
            if (!obj) {
                obj = {};
            }

            var nb = {
                nb_shortname: squash(obj.nb_shortname || ""),
                nb_fullname: squash(obj.nb_fullname || ""),
                nb_country: isoCountry(String(obj.nb_country || "")),
                nb_affiliation: squash(obj.nb_affiliation || guessAffiliation(obj.nb_fullname)),
                nb_scope_toys: !!obj.nb_scope_toys,
                nb_scope_lv: !!obj.nb_scope_lv,
                nb_scope_wer: !!obj.nb_scope_wer,
                nb_scope_sc: !!obj.nb_scope_sc,
                nb_scope_ga: !!obj.nb_scope_ga,
                nb_scope_mslv: !!obj.nb_scope_mslv,
                nb_number_gcts: parseInt(obj.nb_number_gcts, 10) || 0,
                nb_number_gcts_timeline: normalizeTimeline(obj.nb_number_gcts_timeline),
                nb_previous_names: isArray(obj.nb_previous_names) ? obj.nb_previous_names : [],
                nb_shortname_manual: !!obj.nb_shortname_manual
            };

            var k, st, key;

            for (k = 0; k < SCOPE_KEYS.length; k++) {
                key = SCOPE_KEYS[k];
                st = validStatus(obj["nb_status_" + key]);
                nb["nb_status_" + key] = st;

                if (!st && typeof obj["nb_scope_" + key] === "string") {
                    st = validStatus(obj["nb_scope_" + key]);

                    if (st) {
                        nb["nb_status_" + key] = st;
                    }
                }

                if (nb["nb_scope_" + key] && !nb["nb_status_" + key]) {
                    nb["nb_status_" + key] = "notified";
                }
            }

            return nb;
        }

        function hasActiveScope(nb) {
            if (!nb) {
                return false;
            }

            for (var i = 0; i < SCOPE_KEYS.length; i++) {
                if (nb["nb_scope_" + SCOPE_KEYS[i]] && nb["nb_status_" + SCOPE_KEYS[i]] === "notified") {
                    return true;
                }
            }

            return false;
        }

        function deriveAggregateStatus(nb) {
            for (var p = 0; p < STATUS_ORDER.length; p++) {
                for (var i = 0; i < SCOPE_KEYS.length; i++) {
                    if (nb["nb_scope_" + SCOPE_KEYS[i]] && nb["nb_status_" + SCOPE_KEYS[i]] === STATUS_ORDER[p]) {
                        return STATUS_ORDER[p];
                    }
                }
            }

            return "";
        }

        function statusRank(st) {
            for (var p = 0; p < STATUS_ORDER.length; p++) {
                if (STATUS_ORDER[p] === st) {
                    return p;
                }
            }

            return 99;
        }

        function colDef(key) {
            for (var i = 0; i < COLUMN_DEFS.length; i++) {
                if (COLUMN_DEFS[i].key === key) {
                    return COLUMN_DEFS[i];
                }
            }

            return null;
        }

        function colWidth(key) {
            var cd = colDef(key);
            var w = parseInt(config.columnWidths[key], 10);

            if (!cd) {
                return isNaN(w) ? 100 : w;
            }

            return (!isNaN(w) && w >= cd.min) ? w : cd.def;
        }

        function setColWidth(key, w) {
            config.columnWidths[key] = w;
        }

        function applyColumnWidths() {
            var theads = document.getElementsByTagName("thead");
            var ths, i;

            if (!theads.length) {
                return;
            }

            ths = theads[0].getElementsByTagName("th");

            for (i = 0; i < ths.length && i < COLUMN_DEFS.length; i++) {
                ths[i].style.width = colWidth(COLUMN_DEFS[i].key) + "px";
            }
        }

        function autoFitColumn(idx) {
            var tbody = document.getElementById("tableBody");
            var max = 0;
            var i, cell, w;

            if (!tbody || !tbody.rows) {
                return;
            }

            for (i = 0; i < tbody.rows.length; i++) {
                cell = tbody.rows[i].cells[idx];

                if (cell) {
                    w = cell.scrollWidth;

                    if (w > max) {
                        max = w;
                    }
                }
            }

            if (max <= 0) {
                return;
            }

            setColWidth(COLUMN_DEFS[idx].key, Math.min(600, max + 14));
            applyColumnWidths();
            saveConfig();
        }

        function attachColumnResize(th, cd, idx) {
            function nearEdge(ev) {
                ev = ev || window.event;

                return (typeof ev.offsetX === "number")
                    ? (ev.offsetX >= th.offsetWidth - 6)
                    : false;
            }

            th.onmousemove = function(ev) {
                ev = ev || window.event;

                var x = (typeof ev.offsetX === "number") ? ev.offsetX : -1;

                th.style.cursor = (x >= 0 && x >= th.offsetWidth - 6) ? "col-resize" : "pointer";
            };

            th.onmousedown = function(ev) {
                ev = ev || window.event;

                if (!nearEdge(ev) || colResizing) {
                    return;
                }

                var startX = ev.clientX;
                var startW = th.offsetWidth;

                colResizing = true;

                document.onmousemove = function(ev2) {
                    ev2 = ev2 || window.event;

                    setColWidth(cd.key, Math.max(cd.min, startW + ev2.clientX - startX));
                    applyColumnWidths();
                };

                document.onmouseup = function() {
                    document.onmousemove = null;
                    document.onmouseup = null;
                    saveConfig();

                    window.setTimeout(function() {
                        colResizing = false;
                    }, 0);
                };

                if (ev.preventDefault) {
                    ev.preventDefault();
                } else {
                    ev.returnValue = false;
                }
            };

            th.ondblclick = function() {
                autoFitColumn(idx);
            };
        }

        function setupColumnResize() {
            var theads = document.getElementsByTagName("thead");
            var ths, i;

            if (!theads.length) {
                return;
            }

            ths = theads[0].getElementsByTagName("th");

            for (i = 0; i < ths.length && i < COLUMN_DEFS.length; i++) {
                attachColumnResize(ths[i], COLUMN_DEFS[i], i);
            }
        }

        function loadConfig() {
            try {
                if (fileExists(configFile)) {
                    var txt = readTextFile(configFile);
                    var obj = parseJsonSafe(txt);

                    if (typeof obj.step !== "undefined") {
                        var s = parseInt(obj.step, 10);
                        config.step = (!isNaN(s) && s > 0) ? s : 2000;
                    }

                    if (typeof obj.threshold !== "undefined") {
                        var t = parseInt(obj.threshold, 10);
                        config.threshold = (!isNaN(t) && t >= 0) ? t : 1;
                    }

                    if (typeof obj.verbose !== "undefined") {
                        config.verbose = !!obj.verbose;
                    }

                    if (typeof obj.cleanupDone !== "undefined") {
                        config.cleanupDone = !!obj.cleanupDone;
                    }

                    if (typeof obj.proxy !== "undefined") {
                        config.proxy = String(obj.proxy || "");
                    }

                    if (typeof obj.httpEngine !== "undefined") {
                        var eng = String(obj.httpEngine || "").toLowerCase();

                        if (eng === "auto" || eng === "user" || eng === "server") {
                            config.httpEngine = eng;
                        } else {
                            log("Unknown httpEngine value in config.json: " + eng + " (using \"auto\").", "warn");
                        }
                    }

                    if (typeof obj.columnWidths !== "undefined" && obj.columnWidths && typeof obj.columnWidths === "object") {
                        config.columnWidths = {};

                        for (var ci = 0; ci < COLUMN_DEFS.length; ci++) {
                            var cwv = parseInt(obj.columnWidths[COLUMN_DEFS[ci].key], 10);

                            if (!isNaN(cwv) && cwv > 0) {
                                config.columnWidths[COLUMN_DEFS[ci].key] = cwv;
                            }
                        }
                    }

                    log("Loaded config.json", "ok");
                } else {
                    saveConfig();
                    log("config.json not found. Default config created.", "warn");
                }
            } catch (e) {
                log("Failed to load config.json: " + e.message, "err");
            }

            document.getElementById("cfgStep").value = config.step;
            document.getElementById("cfgThreshold").value = config.threshold;
            document.getElementById("cfgVerbose").checked = config.verbose;
        }

        function saveConfig() {
            try {
=== END OF PART 02 — CONTINUES IN NEXT PART (this marker MUST be the last line of this chunk) ===
