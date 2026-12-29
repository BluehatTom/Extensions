# Chrome Extensions

## Page Navigator

[Download Page Navigator v1.2.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Page-Navigator-v1.2.0.zip)

Navigate long pages with **Top, Middle, and End**, live search as you type, heading navigation, previous-position history, and saved reading spots.

### New in v1.2: page-aware chat sidebar

- **Use this page** or **Use selection** to choose the text for a question.
- Summarize, explain, find sections, or extract details into a table.
- Review the attached text before sending it.
- Use answer source buttons to jump to and highlight relevant passages.
- Keep navigation and live search available beside the conversation.

The ZIP contains the extension, a local OpenAI connector, all source files, tests, and a **START-HERE.html** setup guide.

### Install or update

1. Download and extract the ZIP.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Choose **Load unpacked** and select the `page-navigator` folder containing `manifest.json`.
4. Pin the extension and refresh your webpages.

To update without losing settings or reading spots, replace the files in your currently loaded `page-navigator` folder, click **Reload** on the Extensions page, and refresh your webpages. Chrome 116 or later is required.

### Activate page chat

1. Install **Node.js 22 or later** if needed.
2. Open the included `page-navigator-connector` folder and double-click **START-WINDOWS.cmd** (a Mac/Linux start script is also included).
3. Enter your **OpenAI API key** in the connector's local setup page.
4. Copy its separate **connection code** into the Page chat sidebar and choose **Connect**.

Keep the connector running while chatting. The API key stays in memory and is forgotten when the connector closes; enter it again after restarting, or use an existing `OPENAI_API_KEY` environment configuration. The extension saves only the separate connection code. No API key is included in the download or repository.

Page chat uses the OpenAI API and needs model access and available API credits. The default model is `gpt-5.4-mini`. Attached text is sent only when you submit a question. Chat transcripts and captured pages are not saved persistently by the extension or connector.

### ChatGPT website companion

The separate **Open ChatGPT**, **Copy selected text**, and **Copy & open** controls remain available without an API key. You paste and submit text in the ChatGPT website yourself. Navigation, search, and saved spots also work without the local connector.

Automated checks cover navigation, search, context capture, source jumps, sidebar state, and the local connector's HTTP/API boundary. Real Chrome rendering, native Windows launching, and live OpenAI responses were not verified in the build environment. Exact scope is recorded in `page-navigator/VALIDATION.txt`.

### Previous versions

- [Page Navigator v1.1.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Page-Navigator-v1.1.0.zip)
- [Page Navigator v1.0.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Page-Navigator-v1.0.0.zip)

---

## Miami Course List Planner

[Download Miami Course List Planner v1.12.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_12_0.zip)

A Chrome/Edge extension for [Miami University's Course List](https://www.apps.miamioh.edu/courselist/), now organized around **Search**, **Courses**, and **Schedule**, with a separate **Settings & help** area.

### New in v1.12.0

- **Search:** saved searches, program and delivery filters, and saving/editing searches in one place. Existing saved presets remain compatible.
- **Courses:** checkboxes now say **Select**. Use the same selections for needed courses, schedules, or exports. Instructor-name retry appears when names are missing.
- **Needed courses:** each course appears once per term, with its tracked sections grouped underneath. Counts distinguish courses from sections. Course-code entry remains available.
- **Schedule:** switch between **Calendar** and **List**, build from needed courses, add exact selected sections, review conflicts and alternative sections, and retain multiple named schedules.
- **Consistent exports:** one Export dialog chooses the source, format, and filename. Selected sections support Excel/CSV/table PDF; schedules also support a five-day calendar PDF; needed courses support CSV. **All exports and printing keep the working draft and selections.** New schedule, Remove all sections, and Deselect all are explicit actions.
- **Enrollment setting:** default threshold is **16**, adjustable from 1–999. The first number before the slash in Enrollment is the enrolled count. The same threshold drives highlights, shortfalls, and scheduling preference.
- **Complete backup:** one JSON includes saved searches, selected sections, needed courses, the working draft, named schedules, remembered sections, settings, and export filenames. Old preset-only backups remain supported and restore only searches/panel preferences. Merge preserves the current draft and settings, and saves a different imported draft as another named schedule.
- **Settings & help:** backup/restore, threshold, automatic search restoration, instructions, and maintenance are grouped together.

The planner uses only Course List sections already viewed in this browser. It chooses at most one section per course and term, prefers sections below the enrollment threshold, avoids confirmed meeting conflicts, and leaves missing or conflicting requests for review. Unknown dates/times remain flagged. It does not register students.

The **Miami search CSV** option delegates to the university's existing exporter, which determines its scope and filename. Other table exports preserve original source columns and instructor information. PDF/Excel keep all columns on one page wide and continue rows vertically.

### Update without losing saved work

1. Extract the new ZIP to a temporary location.
2. Copy **all files inside** its `Miami_Course_List_Lightweight` folder into the **same folder your existing extension already uses**, replacing files. Include the new `backup.js` and `workspace.js`.
3. At `chrome://extensions` or `edge://extensions`, click **Reload** on the existing extension.
4. Refresh Course List. The display name is now **Miami Course List Planner**.

Keep the existing extension installed and keep its original folder location. Existing storage keys and saved data remain compatible. After updating, use **Settings → Back up everything** to keep a complete copy.

For a first installation, extract to a permanent folder, enable Developer mode, choose **Load unpacked**, and select the inner folder containing `manifest.json`.

### Verification

All seven JavaScript modules passed syntax checks. Focused production-module tests covered backups, legacy imports, merge conflicts, thresholds, grouped entries, and state preservation. Integration tests ran all production scripts with Shadow DOM and actual events in jsdom 31.3.0, covering navigation, exports, schedule building, complete/legacy restoration, and persistence.

Storage, element geometry, and file saving were simulated. Native Chrome/Edge rendering, installed-extension upgrades, native save dialogs, and Miami's live page were not tested for this release. The ZIP contains the user guide and exact validation scope. No new extension permissions were added.

### Previous versions

[1.11.2](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_2.zip) · [1.11.1](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_1.zip) · [1.11.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_0.zip) · [1.10.3](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_3.zip) · [1.10.2](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_2.zip) · [1.10.1](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_1.zip) · [1.10.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_0.zip)
