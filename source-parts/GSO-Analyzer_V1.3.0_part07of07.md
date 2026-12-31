                var editPane = document.getElementById("editPane");

                if (!tableContainer || !logSection || !mainList) {
                    return;
                }

                var vh = document.documentElement.clientHeight || document.body.clientHeight || 800;
                var rectMain = mainList.getBoundingClientRect ? mainList.getBoundingClientRect() : null;
                var mainTop = rectMain ? rectMain.top : mainList.offsetTop;

                var availableHeight = vh - mainTop - 20;

                if (availableHeight < 420) {
                    availableHeight = 420;
                }

                mainList.style.height = availableHeight + "px";
                mainList.style.minHeight = "420px";

                var logVisible = true;

                if (logBody) {
                    var cls = logBody.className || "";

                    if (cls.indexOf("hidden") >= 0) {
                        logVisible = false;
                    }
                }

                if (logVisible) {
                    logSection.style.display = "block";
                    logSection.style.height = "220px";
                    tableContainer.style.bottom = "230px";
                } else {
                    logSection.style.height = "38px";
                    tableContainer.style.bottom = "48px";
                }

                var max20RowsHeight = 36 + (20 * 30);
                var reservedHeight = logSection.offsetHeight + 12;
                var naturalHeight = mainList.clientHeight - reservedHeight;
                var targetHeight = Math.min(max20RowsHeight, Math.max(160, naturalHeight));

                tableContainer.style.height = targetHeight + "px";

                if (editPane) {
                    var rectPane = editPane.getBoundingClientRect ? editPane.getBoundingClientRect() : null;
                    var paneTop = rectPane ? rectPane.top : editPane.offsetTop;
                    var paneHeight = vh - paneTop - 10;

                    if (paneHeight < 200) {
                        paneHeight = 200;
                    }

                    editPane.style.height = paneHeight + "px";
                    editPane.style.overflowY = "auto";
                }
            } catch (e) {
            }
        }

        function toggleLog() {
            var body = document.getElementById("logBody");
            var link = document.getElementById("logToggleLink");

            if (!body) {
                return;
            }

            var cls = body.className || "";

            if (cls.indexOf("hidden") >= 0) {
                body.className = cls.replace("hidden", "").replace(/\s+/g, " ");

                if (link) {
                    link.innerText = "[Hide]";
                }
            } else {
                body.className = (cls + " hidden").replace(/\s+/g, " ");

                if (link) {
                    link.innerText = "[Show]";
                }
            }

            updateLayout();
        }
    </script>
</head>

<body onload="init()">

    <div class="header">
        <div class="title" id="appTitle">GSO Analyzer Pro</div>
        <div class="subtitle" id="appSubtitle">Initializing...</div>
    </div>

    <div class="toolbar">
        <button id="btnStart" type="button" onclick="startFullScan()">Start Scan</button>
        <button id="btnStop" onclick="stopScan()" disabled>Stop Scan</button>
        <button id="btnSync" type="button" onclick="startSync(true)">Sync Register</button>
        <button onclick="addNewNB()">Add NB</button>
        <button onclick="saveData()">Save Data</button>
        <button onclick="reloadAll()">Reload</button>
        <button onclick="exportCSV()">Export CSV</button>
        <button onclick="toggleDiagnostics()">Diagnostics</button>
        <button onclick="toggleLog()">Log</button>
    </div>

    <div class="section">
        <div class="sectionHeader">
            <span>NB List &amp; Editor</span>

            <span class="searchArea">
                Search:
                <input type="text" id="searchInput" onkeyup="renderTable()">
                <span id="recordCount" class="small"></span>
            </span>
        </div>

        <div class="sectionBody mainLayout">

            <div class="mainListContainer" id="mainListContainer">

                <div class="tableContainer" id="tableContainer">
                    <table>
                        <thead>
                            <tr>
                                <th style="width:60px" onclick="setSort('id')">ID</th>
                                <th style="width:120px" onclick="setSort('nb_shortname')">Short Name</th>
                                <th onclick="setSort('nb_fullname')">Full Name</th>
                                <th style="width:45px" onclick="setSort('nb_country')">Cty</th>
                                <th style="width:110px" onclick="setSort('nb_affiliation')">Affiliation</th>
                                <th style="width:175px">Scopes</th>
                                <th style="width:95px" onclick="setSort('nb_status_agg')">Status</th>
                                <th style="width:85px" onclick="setSort('nb_number_gcts')">GCTS Max</th>
                            </tr>
                        </thead>
                        <tbody id="tableBody"></tbody>
                    </table>
                </div>

                <div class="section" id="logSection">
                    <div class="sectionHeader">
                        System Log

                        <span
                            id="logToggleLink"
                            style="float:right; cursor:pointer; margin-left:8px;"
                            onclick="toggleLog()"
                        >[Hide]</span>

                        <span
                            style="float:right; cursor:pointer;"
                            onclick="clearLog()"
                        >[Clear]</span>
                    </div>

                    <div class="sectionBody" id="logBody">
                        <div id="logOutput" class="logBox"></div>
                    </div>
                </div>
            </div>

            <div class="editPane" id="editPane">

                <div class="sidebarSectionHeader">Selected Record</div>

                <div
                    id="selectedLabel"
                    class="small"
                    style="margin-bottom:6px;"
                >Selected NB: none</div>

                <div class="fieldRow">
                    <span class="fieldLabel">ID</span>
                    <span class="fieldInput">
                        <input type="text" id="fldId" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Short Name</span>
                    <span class="fieldInput">
                        <input type="text" id="fldShort" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Full Name</span>
                    <span class="fieldInput">
                        <input type="text" id="fldFull" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Country (ISO)</span>
                    <span class="fieldInput">
                        <input type="text" id="fldCountry" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Affiliation</span>
                    <span class="fieldInput">
                        <input type="text" id="fldAff" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Scopes</span>

                    <span class="fieldInput">
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldtoys" disabled> TOYS</label>
                            <select id="sttoys" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldlv" disabled> LV</label>
                            <select id="stlv" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldwer" disabled> WER</label>
                            <select id="stwer" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldsc" disabled> MS-SC</label>
                            <select id="stsc" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldga" disabled> MS-GA</label>
                            <select id="stga" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                        <div class="scopeRow">
                            <label><input type="checkbox" id="fldmslv" disabled> MS-LV</label>
                            <select id="stmslv" class="statusSelect" disabled>
                                <option value="">-</option>
                                <option value="notified">Notified</option>
                                <option value="suspended">Suspended</option>
                                <option value="withdrawn">Withdrawn</option>
                                <option value="expired">Expired</option>
                            </select>
                        </div>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">GCTS Max</span>
                    <span class="fieldInput">
                        <input type="text" id="fldGcts" disabled>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">&nbsp;</span>

                    <span class="fieldInput">
                        <button id="btnSave" onclick="saveSelected()" disabled>Save</button>
                        <button id="btnDeleteSide" onclick="deleteSelected()" disabled>Delete</button>
                        <button id="btnCancel" onclick="cancelEdit()" disabled>Cancel</button>
                    </span>
                </div>

                <div id="prevNames" class="small" style="margin-bottom:6px;">No previous names recorded.</div>

                <div class="sidebarDivider"></div>

                <div class="sidebarSectionHeader">GCTS Timeline</div>

                <div id="timelineInfo" class="small timelineInfo">
                    No NB selected.
                </div>

                <div class="timelineContainer">
                    <table class="timelineTable">
                        <thead>
                            <tr>
                                <th style="width:110px">Date</th>
                                <th style="width:75px">GCTS Max</th>
                                <th>Difference</th>
                            </tr>
                        </thead>

                        <tbody id="timelineBody">
                            <tr>
                                <td colspan="3" class="timelineEmpty">
                                    No timeline data available.
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <div class="sidebarDivider"></div>

<div class="sidebarSectionHeader">Settings</div>

                <div class="fieldRow">
                    <span class="fieldLabel">Big Step</span>
                    <span class="fieldInput">
                        <input type="text" id="cfgStep">
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Threshold</span>
                    <span class="fieldInput">
                        <input type="text" id="cfgThreshold">
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">Verbose</span>

                    <span class="fieldInput">
                        <label>
                            <input type="checkbox" id="cfgVerbose">
                            Verbose log
                        </label>
                    </span>
                </div>

                <div class="fieldRow">
                    <span class="fieldLabel">&nbsp;</span>

                    <span class="fieldInput">
                        <button onclick="applySettings()">Apply</button>
                    </span>
                </div>

                <div class="small" style="margin-top:6px;">
                    App folder:
                    <span id="appPath"></span>
                </div>

                <div class="small" id="statusText">Initializing...</div>

                <div class="sidebarDivider"></div>

                <div class="sidebarSectionHeader">Diagnostics</div>

                <div id="diagPanel">

                    <div class="fieldRow">
                        <span class="fieldLabel">NB ID</span>

                        <span class="fieldInput">
                            <input type="text" id="diagNb" value="0007">
                        </span>
                    </div>

                    <div class="fieldRow">
                        <span class="fieldLabel">GCTS</span>

                        <span class="fieldInput">
                            <input type="text" id="diagVal" value="3952">
                        </span>
                    </div>

                    <div class="fieldRow">
                        <span class="fieldLabel">&nbsp;</span>

                        <span class="fieldInput">
                            <button onclick="runDiagnostic()">Run Diagnostic</button>
                            <button onclick="dumpListHtml()">Dump List HTML</button>
                        </span>
                    </div>

                    <div class="fieldRow">
                        <span class="fieldLabel">Import</span>

                        <span class="fieldInput">
                            <input type="text" id="importPath">
                        </span>
                    </div>

                    <div class="fieldRow">
                        <span class="fieldLabel">&nbsp;</span>

                        <span class="fieldInput">
                            <button onclick="importGctsTimeline()">Import Timeline</button>
                        </span>
                    </div>

                    <div class="fieldRow">
                        <span class="fieldLabel">URL</span>
                    </div>
                    <div id="diagUrl" class="diagBox"></div>

                    <div class="fieldRow">
                        <span class="fieldLabel">Status</span>
                    </div>
                    <div id="diagStatus" class="diagBox"></div>

                    <div class="fieldRow">
                        <span class="fieldLabel">Result</span>
                    </div>
                    <div id="diagResult" class="diagBox"></div>

                    <div class="fieldRow">
                        <span class="fieldLabel">HTML</span>
                    </div>
                    <div id="diagHtml" class="diagBox"></div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
=== END OF PART 07/7 — FILE COMPLETE ===
