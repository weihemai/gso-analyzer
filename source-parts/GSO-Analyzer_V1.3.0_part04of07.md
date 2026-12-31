                td.style.width = "75px";
                td.appendChild(document.createTextNode(String(currentValue)));

                td = tr.insertCell(-1);

                if (i < dates.length - 1) {
                    previousValue = parseInt(timeline[dates[i + 1]], 10) || 0;
                    difference = currentValue - previousValue;

                    if (difference > 0) {
                        td.className = "timelineDifferencePositive";
                        td.appendChild(
                            document.createTextNode("+" + difference)
                        );
                    } else if (difference < 0) {
                        td.className = "timelineDifferenceNegative";
                        td.appendChild(
                            document.createTextNode(String(difference))
                        );
                    } else {
                        td.className = "timelineDifferenceNeutral";
                        td.appendChild(document.createTextNode("0"));
                    }
                } else {
                    td.className = "timelineDifferenceNeutral";
                    td.appendChild(document.createTextNode("-"));
                }

                tbody.appendChild(tr);
            }
        }

        function clearForm() {
            document.getElementById("fldId").value = "";
            document.getElementById("fldShort").value = "";
            document.getElementById("fldFull").value = "";
            document.getElementById("fldCountry").value = "";
            document.getElementById("fldAff").value = "";

            var k, key;

            for (k = 0; k < SCOPE_KEYS.length; k++) {
                key = SCOPE_KEYS[k];
                document.getElementById("fld" + key).checked = false;
                document.getElementById("st" + key).value = "";
                document.getElementById("st" + key).disabled = true;
            }

            document.getElementById("fldGcts").value = "0";

            setText("selectedLabel", "Selected NB: none");
            setText("prevNames", "No previous names recorded.");

            renderTimeline("");
        }

        function setSidebarEnabled(enabled) {
            var idsInputs = [
                "fldId",
                "fldShort",
                "fldFull",
                "fldCountry",
                "fldAff",
                "fldtoys",
                "fldlv",
                "fldwer",
                "fldsc",
                "fldga",
                "fldmslv",
                "sttoys",
                "stlv",
                "stwer",
                "stsc",
                "stga",
                "stmslv",
                "fldGcts"
            ];

            var idsButtons = [
                "btnSave",
                "btnDeleteSide",
                "btnCancel"
            ];

            var i, el;

            for (i = 0; i < idsInputs.length; i++) {
                el = document.getElementById(idsInputs[i]);

                if (el) {
                    el.disabled = !enabled;
                }
            }

            for (i = 0; i < idsButtons.length; i++) {
                el = document.getElementById(idsButtons[i]);

                if (el) {
                    el.disabled = !enabled;
                }
            }
        }

        function saveSelected() {
            var oldId = selectedId;
            var newId = trim(document.getElementById("fldId").value);
            var oldNb, oldGcts, newGcts, nb, k, key;

            if (!oldId || !NBs[oldId]) {
                alert("No NB selected.");
                return;
            }

            if (!/^\d{4,6}$/.test(newId)) {
                alert("ID must be 4-6 digits (e.g. 0007).");
                return;
            }

            oldNb = NBs[oldId];

            var gctsRaw = trim(document.getElementById("fldGcts").value);
            var parsedGcts = parseInt(gctsRaw, 10);

            if (gctsRaw === "" || isNaN(parsedGcts) || parsedGcts < 0) {
                alert("GCTS max must be a non-negative number.");
                return;
            }

            newGcts = parsedGcts;
            oldGcts = parseInt(oldNb.nb_number_gcts, 10) || 0;

            var shortRaw = squash(document.getElementById("fldShort").value);

            if (shortRaw === "") {
                alert("Short name cannot be empty.");
                return;
            }

            nb = {
                nb_shortname: shortRaw,
                nb_fullname: squash(document.getElementById("fldFull").value),
                nb_country: isoCountry(document.getElementById("fldCountry").value),
                nb_affiliation: squash(document.getElementById("fldAff").value) || guessAffiliation(squash(document.getElementById("fldFull").value)),
                nb_number_gcts: newGcts,
                nb_number_gcts_timeline: cloneTimeline(oldNb.nb_number_gcts_timeline),
                nb_previous_names: oldNb.nb_previous_names || [],
                nb_shortname_manual: oldNb.nb_shortname_manual || (shortRaw !== oldNb.nb_shortname)
            };

            for (k = 0; k < SCOPE_KEYS.length; k++) {
                key = SCOPE_KEYS[k];
                var cb = document.getElementById("fld" + key);
                var sel = document.getElementById("st" + key);

                nb["nb_scope_" + key] = cb.checked;
                nb["nb_status_" + key] = cb.checked ? (validStatus(sel.value) || "notified") : "";
            }

            if (newGcts !== oldGcts) {
                addTimelineEntry(nb, getDateStamp(), newGcts);
                log(
                    "Timeline updated for " + oldId +
                    ": " + oldGcts + " => " + newGcts,
                    "ok"
                );
            }

            if (newId !== oldId) {
                if (NBs[newId]) {
                    alert("ID already exists: " + newId);
                    return;
                }

                delete NBs[oldId];
                NBs[newId] = nb;
                selectedId = newId;

                if (updatedThisSession[oldId]) {
                    updatedThisSession[newId] = true;
                    delete updatedThisSession[oldId];
                }

                log("NB ID changed from " + oldId + " to " + newId, "warn");
            } else {
                NBs[oldId] = nb;
            }

            saveData();
            renderTable();
            loadSelectedToForm(selectedId);
        }

        function cancelEdit() {
            selectedId = "";

            clearForm();
            setSidebarEnabled(false);
            renderTable();
        }

        function padId(n) {
            n = String(n);

            while (n.length < 4) {
                n = "0" + n;
            }

            return n;
        }

        function nextFreeId() {
            var maxId = 0;
            var k, n;

            for (k in NBs) {
                if (NBs.hasOwnProperty(k)) {
                    n = parseInt(k, 10);

                    if (!isNaN(n) && n > maxId) {
                        maxId = n;
                    }
                }
            }

            return padId(maxId + 1);
        }

        function addNewNB() {
            var id = nextFreeId();
            var k, key;

            NBs[id] = {
                nb_shortname: "NEW-" + id,
                nb_fullname: "",
                nb_country: "",
                nb_affiliation: "",
                nb_number_gcts: 0,
                nb_number_gcts_timeline: {},
                nb_previous_names: [],
                nb_shortname_manual: false
            };

            for (k = 0; k < SCOPE_KEYS.length; k++) {
                key = SCOPE_KEYS[k];
                NBs[id]["nb_scope_" + key] = false;
                NBs[id]["nb_status_" + key] = "";
            }

            selectedId = id;

            saveData();
            renderTable();
            loadSelectedToForm(id);
            setSidebarEnabled(true);

            log("Added new NB: " + id, "ok");
        }

        function deleteSelected() {
            if (!selectedId || !NBs[selectedId]) {
                alert("No NB selected.");
                return;
            }

            if (!confirm("Delete NB " + selectedId + " (" + NBs[selectedId].nb_shortname + ")?")) {
                return;
            }

            delete NBs[selectedId];
            delete updatedThisSession[selectedId];

            log("Deleted NB: " + selectedId, "warn");

            selectedId = "";

            saveData();
            renderTable();

            clearForm();
            setSidebarEnabled(false);
        }

        function setSort(k) {
            if (colResizing) {
                return;
            }

            if (sortKey === k) {
                sortAsc = !sortAsc;
            } else {
                sortKey = k;
                sortAsc = true;
            }

            renderTable();
        }

        function applySettings() {
            var s = parseInt(document.getElementById("cfgStep").value, 10);
            var t = parseInt(document.getElementById("cfgThreshold").value, 10);

            if (isNaN(s) || s < 100 || s > 1000000) {
                alert("Big Step must be between 100 and 1,000,000.");
                return;
            }

            if (isNaN(t) || t < 0 || t > 10000) {
                alert("Threshold must be between 0 and 10,000.");
                return;
            }

            config.step = s;
            config.threshold = t;
            config.verbose = document.getElementById("cfgVerbose").checked;

            saveConfig();
            updateStatus("Settings applied");
        }

        function exportCSV() {
            try {
                var path = appFolder + "\\GSO_Data_" + getDateStamp() + ".csv";
                var csv = "ID,ShortName,FullName,Country,Affiliation,Toys,StatusToys,LV,StatusLV,WER,StatusWER,MS-SC,StatusSC,MS-GA,StatusGA,MS-LV,StatusMSLV,OverallStatus,GCTS_Max\r\n";
                var k, n, agg, row, i, c;

                for (k in NBs) {
                    if (NBs.hasOwnProperty(k)) {
                        n = NBs[k];
                        agg = deriveAggregateStatus(n);
                        row = [
                            k,
                            n.nb_shortname,
                            n.nb_fullname,
                            n.nb_country,
                            n.nb_affiliation || guessAffiliation(n.nb_fullname)
                        ];

                        for (i = 0; i < SCOPE_KEYS.length; i++) {
                            row.push(n["nb_scope_" + SCOPE_KEYS[i]] ? "true" : "false");
                            row.push(n["nb_status_" + SCOPE_KEYS[i]] || "");
                        }

                        row.push(agg ? STATUS_LABELS[agg] : "");
                        row.push(String(n.nb_number_gcts));

                        for (c = 0; c < row.length; c++) {
                            row[c] = csvCell(row[c]);
                        }

                        csv += row.join(",") + "\r\n";
                    }
                }

                writeTextFile(path, csv);

                log("CSV exported: " + path, "ok");
                alert("CSV exported:\n" + path);
            } catch (e) {
                log("CSV export failed: " + e.message, "err");
                alert("CSV export failed: " + e.message);
            }
        }

        function csvCell(s) {
            s = String(s);
            s = s.replace(/"/g, "\"\"");

            return "\"" + s + "\"";
        }

        function getDateStamp() {
            var d = new Date();

            return d.getFullYear() + "-" +
                pad(d.getMonth() + 1) + "-" +
                pad(d.getDate());
        }

        function reloadAll() {
            if (isScanning || isSyncing) {
                alert("Stop scan/sync first.");
                return;
            }

            loadConfig();
            loadData();
            maybeRunDataCleanup();
            renderTable();

            updatedThisSession = {};

            updateStatus("Reloaded from disk");
        }

        function setBusyUI(scanning, syncing) {
            document.getElementById("btnStart").disabled = scanning;
            document.getElementById("btnStop").disabled = !scanning;
            document.getElementById("btnSync").disabled = syncing || scanning;
        }

        function netHint() {
            return " ServerXMLHTTP uses the machine-level WinHTTP proxy, not Internet Explorer settings. If a proxy is required, set \"proxy\": \"proxyserver:port\" in config.json and restart, or run \u0027netsh winhttp import proxy source=ie\u0027 as administrator.";
        }

        function httpSend(xhr, url) {
            xhr.open("GET", url, false);
            xhr.setRequestHeader("Cache-Control", "no-cache, max-age=0");
            xhr.setRequestHeader("Pragma", "no-cache");
            xhr.send();

            return {
                status: xhr.status,
                text: xhr.responseText
            };
        }

        function httpGet(url) {
            var engine = config.httpEngine || "auto";

            if (engine === "user") {
                return httpSend(new ActiveXObject("MSXML2.XMLHTTP"), url);
            }

            if (engine === "auto" && userProxyPreferred) {
                try {
                    return httpSend(new ActiveXObject("MSXML2.XMLHTTP"), url);
                } catch (e0) {
                    userProxyPreferred = false;
                    log("User-proxy request failed (" + e0.message + "); falling back to ServerXMLHTTP.", "warn");
                }
            }

            try {
                var xhr = new ActiveXObject("MSXML2.ServerXMLHTTP.6.0");

                if (config.proxy) {
                    try {
                        xhr.setProxy(2, config.proxy);
                    } catch (pe) {
                        log("setProxy failed (" + pe.message + "); using default WinHTTP config.", "warn");
                    }
                }

                xhr.setTimeouts(5000, 5000, 10000, 30000);

                return httpSend(xhr, url);
            } catch (e1) {
                if (engine === "server") {
                    throw new Error(e1.message + (config.proxy ? "" : netHint()));
                }

                try {
                    var fb = new ActiveXObject("MSXML2.XMLHTTP");

                    log("ServerXMLHTTP failed (" + e1.message + "); retrying via MSXML2.XMLHTTP with the user proxy settings." + (config.proxy ? "" : netHint()), "warn");
                    userProxyPreferred = true;

                    return httpSend(fb, url);
                } catch (e2) {
                    throw new Error(e1.message + "; " + e2.message + (config.proxy ? "" : netHint()));
                }
            }
        }

        function checkUrl(nb, val) {
            var url = "https://www.gso.org.sa/nb/coc/" + nb + "-" + val;
            var res = httpGet(url);

            if (res.status !== 200) {
                throw new Error("HTTP " + res.status);
            }

            var text = res.text || "";
            var exists = (text.indexOf("Invalid GCTS No") === -1);

            if (config.verbose) {
                log(
                    nb + "-" + val + ": " +
                    (exists ? "FOUND" : "NOT FOUND") +
                    " [HTTP " + res.status + "]",
                    exists ? "ok" : "info"
                );
            }

            return {
                exists: exists,
                html: text,
                url: url,
                status: res.status
            };
        }

        function addTimelineEntry(nb, dateKey, gctsValue) {
            if (!nb) {
                return;
            }

            if (!nb.nb_number_gcts_timeline) {
                nb.nb_number_gcts_timeline = {};
            }

            gctsValue = parseInt(gctsValue, 10);

            if (isNaN(gctsValue) || gctsValue < 0) {
                gctsValue = 0;
            }

            nb.nb_number_gcts_timeline[dateKey] = gctsValue;
        }

        function updateNbGctsWithTimeline(nb, gctsValue) {
            gctsValue = parseInt(gctsValue, 10);

            if (isNaN(gctsValue) || gctsValue < 0) {
                gctsValue = 0;
            }

            nb.nb_number_gcts = gctsValue;
            addTimelineEntry(nb, getDateStamp(), gctsValue);
        }

        function digitsOnly(key) {
            return String(key).replace(/\D/g, "");
        }

        function latestTimelineValue(nb) {
            var timeline = nb.nb_number_gcts_timeline || {};
            var bestKey = "";
            var bestVal = 0;
            var k, v;

            for (k in timeline) {
                if (timeline.hasOwnProperty(k)) {
                    if (bestKey === "" || k > bestKey) {
                        bestKey = k;
                        v = parseInt(timeline[k], 10);
                        bestVal = isNaN(v) ? 0 : v;
                    }
                }
            }

            return bestVal;
        }

        function importGctsTimeline() {
            var path = trim(document.getElementById("importPath").value);

            if (path === "") {
                alert("Enter the path to the existing data.json first.");
                return;
            }

            try {
                var raw = parseJsonSafe(readTextFile(path));

                if (!raw || typeof raw !== "object") {
                    throw new Error("not a valid data.json structure");
                }

                var todayKey = getDateStamp();
                var added = 0;
                var matched = 0;
                var unmatched = 0;
                var gctsSet = 0;
                var k, rec, oldTimeline, id, cur, dateKey, val, best;

                for (k in raw) {
                    if (!raw.hasOwnProperty(k)) {
=== END OF PART 04 — CONTINUES IN NEXT PART (this marker MUST be the last line of this chunk) ===
