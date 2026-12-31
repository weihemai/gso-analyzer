                writeTextFile(configFile, stringifyJson(config));
                log("Saved config.json", "ok");
            } catch (e) {
                log("Failed to save config.json: " + e.message + zoneHint(), "err");
            }
        }

        function loadData() {
            try {
                if (!fileExists(dataFile)) {
                    log("data.json not found in app folder.", "warn");
                    NBs = {};
                    selectedId = "";
                    clearForm();
                    setSidebarEnabled(false);
                    return;
                }

                var txt = readTextFile(dataFile);
                var raw = parseJsonSafe(txt);
                var clean = {};

                for (var k in raw) {
                    if (raw.hasOwnProperty(k)) {
                        clean[k] = normalizeNB(k, raw[k]);
                    }
                }

                NBs = clean;

                log("Loaded data.json with " + countKeys(NBs) + " record(s) (schema v2).", "ok");

                selectedId = "";
                clearForm();
                setSidebarEnabled(false);
            } catch (e) {
                NBs = {};
                log("Failed to load data.json: " + e.message, "err");
            }
        }

        function saveData() {
            try {
                writeTextFile(dataFile, stringifyJson(NBs));
                updateStatus("Data saved");
                log("Saved data.json", "ok");
            } catch (e) {
                log("Failed to save data.json: " + e.message + zoneHint(), "err");
                alert("Failed to save data.json: " + e.message);
            }
        }

        function isCorruptName(name) {
            var n = String(name || "");
            return trim(n) === "" || n.indexOf("********") >= 0;
        }

        function shortnameExists(name, excludeId) {
            for (var id in NBs) {
                if (NBs.hasOwnProperty(id) && id !== excludeId && NBs[id].nb_shortname === name) {
                    return true;
                }
            }

            return false;
        }

        function proposeShortnameCleanup() {
            var proposals = [];
            var ids = [];

            for (var id in NBs) {
                if (NBs.hasOwnProperty(id)) {
                    ids.push(id);
                }
            }

            ids.sort();

            for (var i = 0; i < ids.length; i++) {
                var nb = NBs[ids[i]];
                var cur = nb.nb_shortname;
                var fixed = cur;

                if (/-KSA$/i.test(cur)) {
                    fixed = cur.replace(/-KSA$/i, "-SA");
                } else if (/-UK$/i.test(cur)) {
                    fixed = cur.replace(/-UK$/i, "-GB");
                }

                if (fixed !== cur && fixed !== "" && !shortnameExists(fixed, ids[i])) {
                    proposals.push({ id: ids[i], from: cur, to: fixed });
                }
            }

            return proposals;
        }

        function maybeRunDataCleanup() {
            if (config.cleanupDone || countKeys(NBs) === 0) {
                return;
            }

            var proposals = proposeShortnameCleanup();
            var changedCountry = 0;
            var repairedNames = 0;
            var id, nb;

            for (id in NBs) {
                if (NBs.hasOwnProperty(id)) {
                    nb = NBs[id];

                    if (COUNTRY_FULL_TO_ISO.hasOwnProperty(String(nb.nb_country).toUpperCase())) {
                        changedCountry++;
                    }

                    if (isCorruptName(nb.nb_fullname)) {
                        repairedNames++;
                    }
                }
            }

            if (proposals.length === 0 && changedCountry === 0 && repairedNames === 0) {
                config.cleanupDone = true;
                saveConfig();
                return;
            }

            var msg = "One-time data cleanup:\n\n";

            if (proposals.length > 0) {
                msg += "Shortname country codes (KSA->SA, UK->GB):\n";

                for (var i2 = 0; i2 < proposals.length; i2++) {
                    msg += "  " + proposals[i2].id + ": " + proposals[i2].from + " -> " + proposals[i2].to + "\n";
                }

                msg += "\n";
            }

            if (changedCountry > 0) {
                msg += changedCountry + " country field(s) will be normalized to ISO 3166 codes (e.g. EGYPT -> EG).\n";
            }

            if (repairedNames > 0) {
                msg += repairedNames + " corrupted name(s) detected - these will be repaired by the first register sync.\n";
            }

            msg += "\nApply?";

            if (confirm(msg)) {
                for (var j = 0; j < proposals.length; j++) {
                    NBs[proposals[j].id].nb_shortname = proposals[j].to;
                    log("Cleanup: " + proposals[j].id + " shortname " + proposals[j].from + " -> " + proposals[j].to, "ok");
                }

                for (var id2 in NBs) {
                    if (NBs.hasOwnProperty(id2)) {
                        NBs[id2].nb_country = isoCountry(NBs[id2].nb_country);
                    }
                }

                saveData();
            } else {
                log("Data cleanup declined by user.", "warn");
            }

            config.cleanupDone = true;
            saveConfig();
        }

        function getList() {
            var list = [];
            var filterElem = document.getElementById("searchInput");
            var filter = "";
            var id, item, text;

            if (filterElem && typeof filterElem.value === "string") {
                filter = filterElem.value.toLowerCase();
            }

            for (id in NBs) {
                if (NBs.hasOwnProperty(id)) {
                    item = NBs[id];

                    text = (
                        id + " " +
                        item.nb_shortname + " " +
                        item.nb_fullname + " " +
                        item.nb_country
                    ).toLowerCase();

                    if (filter === "" || text.indexOf(filter) >= 0) {
                        list.push({
                            id: id,
                            nb_shortname: item.nb_shortname,
                            nb_fullname: item.nb_fullname,
                            nb_country: item.nb_country,
                            nb_affiliation: item.nb_affiliation,
                            nb_status_agg: deriveAggregateStatus(item),
                            nb_active: hasActiveScope(item),
                            nb_number_gcts: item.nb_number_gcts
                        });
                    }
                }
            }

            list.sort(function(a, b) {
                var va, vb;

                if (sortKey === "nb_number_gcts") {
                    va = parseInt(a.nb_number_gcts, 10) || 0;
                    vb = parseInt(b.nb_number_gcts, 10) || 0;

                    return sortAsc ? (va - vb) : (vb - va);
                }

                if (sortKey === "nb_status_agg") {
                    va = statusRank(a.nb_status_agg);
                    vb = statusRank(b.nb_status_agg);

                    return sortAsc ? (va - vb) : (vb - va);
                }

                va = String(a[sortKey]).toLowerCase();
                vb = String(b[sortKey]).toLowerCase();

                if (va < vb) {
                    return sortAsc ? -1 : 1;
                }

                if (va > vb) {
                    return sortAsc ? 1 : -1;
                }

                return 0;
            });

            return list;
        }

        function renderTable() {
            var tbody = document.getElementById("tableBody");

            if (!tbody) {
                log("renderTable: tableBody element not found.", "err");
                return;
            }

            var list = getList();
            var i, item, nb, tr, td, cls, k, chip, anyScope = false, activeCount = 0, shortB;

            while (tbody.firstChild) {
                tbody.removeChild(tbody.firstChild);
            }

            for (i = 0; i < list.length; i++) {
                item = list[i];
                nb = NBs[item.id];

                tr = document.createElement("tr");
                cls = "";

                if (item.id === selectedId) {
                    cls = "selected";
                }

                if (updatedThisSession[item.id]) {
                    cls = cls ? (cls + " updated") : "updated";
                }

                if (!item.nb_active) {
                    cls = cls ? (cls + " muted") : "muted";
                }

                tr.className = cls;
                tr.onclick = makeSelectHandler(item.id);

                td = tr.insertCell(-1);
                td.style.width = colWidth("id") + "px";
                td.appendChild(document.createTextNode(item.id));

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_shortname") + "px";

                shortB = document.createElement("b");
                shortB.appendChild(document.createTextNode(item.nb_shortname));
                td.appendChild(shortB);

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_fullname") + "px";
                td.appendChild(document.createTextNode(item.nb_fullname));

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_country") + "px";
                td.appendChild(document.createTextNode(item.nb_country));

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_affiliation") + "px";
                td.appendChild(document.createTextNode(item.nb_affiliation || "-"));

                td = tr.insertCell(-1);
                td.style.width = colWidth("scopes") + "px";

                for (k = 0; k < SCOPE_KEYS.length; k++) {
                    if (nb["nb_scope_" + SCOPE_KEYS[k]]) {
                        anyScope = true;

                        chip = document.createElement("span");
                        chip.className = "chip " + (nb["nb_status_" + SCOPE_KEYS[k]] || "notified");
                        chip.appendChild(document.createTextNode(SCOPE_LABELS[SCOPE_KEYS[k]]));
                        td.appendChild(chip);
                    }
                }

                if (!anyScope) {
                    td.appendChild(document.createTextNode("-"));
                }

                anyScope = false;

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_status_agg") + "px";

                chip = document.createElement("span");
                chip.className = "chip " + (item.nb_status_agg || "none");
                chip.appendChild(document.createTextNode(item.nb_status_agg ? STATUS_LABELS[item.nb_status_agg] : "none"));
                td.appendChild(chip);

                if (item.nb_active || !(parseInt(item.nb_number_gcts, 10) > 0)) {
                    activeCount++;
                }

                td = tr.insertCell(-1);
                td.style.width = colWidth("nb_number_gcts") + "px";
                td.appendChild(document.createTextNode(String(item.nb_number_gcts)));

                tbody.appendChild(tr);
            }

            setText("recordCount", list.length + " record(s) | " + activeCount + " scannable");
            updateLayout();
        }

        function makeSelectHandler(id) {
            return function() {
                selectNB(id);
            };
        }

        function selectNB(id) {
            selectedId = id;

            loadSelectedToForm(id);
            setSidebarEnabled(true);
            renderTable();
        }

        function makeScopeHandler(key) {
            return function() {
                onScopeCheckbox(key);
            };
        }

        function onScopeCheckbox(key) {
            var cb = document.getElementById("fld" + key);
            var sel = document.getElementById("st" + key);

            if (!cb || !sel) {
                return;
            }

            if (cb.checked) {
                sel.disabled = false;

                if (!validStatus(sel.value)) {
                    sel.value = "notified";
                }
            } else {
                sel.disabled = true;
                sel.value = "";
            }
        }

        var EDIT_INPUT_IDS = [
            "fldId",
            "fldShort",
            "fldFull",
            "fldCountry",
            "fldAff",
            "fldGcts"
        ];

        function isEditInput(el) {
            var i;

            for (i = 0; i < EDIT_INPUT_IDS.length; i++) {
                if (el.id === EDIT_INPUT_IDS[i]) {
                    return true;
                }
            }

            return false;
        }

        function editorKeydown(ev) {
            var el, tag, type;

            ev = ev || window.event;

            if (!ev || ev.keyCode !== 13) {
                return true;
            }

            el = ev.srcElement || null;

            if (!el) {
                return true;
            }

            tag = String(el.tagName || "").toLowerCase();

            if (tag === "input") {
                type = String(el.type || "text").toLowerCase();

                if (type !== "text") {
                    return true;
                }
            } else if (tag !== "select") {
                return true;
            }

            ev.returnValue = false;
            ev.cancelBubble = true;

            if (tag === "input" && isEditInput(el) && !el.disabled) {
                saveSelected();
            }

            return false;
        }

        function attachEditorHandlers() {
            var i, key, cb;

            for (i = 0; i < SCOPE_KEYS.length; i++) {
                key = SCOPE_KEYS[i];
                cb = document.getElementById("fld" + key);

                if (cb) {
                    cb.onclick = makeScopeHandler(key);
                }
            }

            document.onkeydown = editorKeydown;
        }

        function loadSelectedToForm(id) {
            var nb = NBs[id];

            if (!nb) {
                return;
            }

            document.getElementById("fldId").value = id;
            document.getElementById("fldShort").value = nb.nb_shortname;
            document.getElementById("fldFull").value = nb.nb_fullname;
            document.getElementById("fldCountry").value = nb.nb_country;
            document.getElementById("fldAff").value = nb.nb_affiliation || "";

            var k, key, prev = "";

            for (k = 0; k < SCOPE_KEYS.length; k++) {
                key = SCOPE_KEYS[k];
                document.getElementById("fld" + key).checked = !!nb["nb_scope_" + key];
                document.getElementById("st" + key).value = nb["nb_status_" + key] || "";
                document.getElementById("st" + key).disabled = !nb["nb_scope_" + key];
            }

            document.getElementById("fldGcts").value = nb.nb_number_gcts;

            setText("selectedLabel", "Selected NB: " + id);

            for (k = 0; k < nb.nb_previous_names.length; k++) {
                var pn = nb.nb_previous_names[k];

                prev += (prev ? " | " : "") + (pn && pn.name ? pn.name : String(pn));
            }

            setText("prevNames", prev ? "Previous names: " + prev : "No previous names recorded.");

            renderTimeline(id);
        }

        function renderTimeline(id) {
            var tbody = document.getElementById("timelineBody");
            var info = document.getElementById("timelineInfo");
            var nb, timeline, dates;
            var i, tr, td, dateKey, currentValue, previousValue, difference;

            if (!tbody) {
                return;
            }

            while (tbody.firstChild) {
                tbody.removeChild(tbody.firstChild);
            }

            if (!id || !NBs[id]) {
                if (info) {
                    info.innerText = "No NB selected.";
                }

                tr = document.createElement("tr");

                td = tr.insertCell(-1);
                td.colSpan = 3;
                td.className = "timelineEmpty";
                td.appendChild(document.createTextNode("No timeline data available."));

                tbody.appendChild(tr);
                return;
            }

            nb = NBs[id];
            timeline = nb.nb_number_gcts_timeline || {};
            dates = [];

            for (dateKey in timeline) {
                if (timeline.hasOwnProperty(dateKey)) {
                    dates.push(dateKey);
                }
            }

            dates.sort();
            dates.reverse();

            if (info) {
                if (dates.length === 0) {
                    info.innerText = "No historical snapshots stored.";
                } else {
                    info.innerText =
                        dates.length + " snapshot(s) | Latest: " +
                        dates[0] + " = " + timeline[dates[0]];
                }
            }

            if (dates.length === 0) {
                tr = document.createElement("tr");

                td = tr.insertCell(-1);
                td.colSpan = 3;
                td.className = "timelineEmpty";
                td.appendChild(document.createTextNode("No timeline data available."));

                tbody.appendChild(tr);
                return;
            }

            for (i = 0; i < dates.length; i++) {
                dateKey = dates[i];
                currentValue = parseInt(timeline[dateKey], 10) || 0;

                tr = document.createElement("tr");

                td = tr.insertCell(-1);
                td.style.width = "110px";
                td.appendChild(document.createTextNode(dateKey));

                td = tr.insertCell(-1);
=== END OF PART 03 — CONTINUES IN NEXT PART (this marker MUST be the last line of this chunk) ===
