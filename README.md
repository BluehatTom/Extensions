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

## Miami Course List Lightweight

[Download Miami Course List Lightweight v1.11.2](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_2.zip)

**New in v1.11.2:** **Print 5-day PDF keeps all checked courses and the working draft**, including its active saved-schedule association. You can print again or continue editing after saving the calendar. Canceling or failing to save the PDF also preserves selections. Updated the button help and status text. The separate table exports in **Export schedule & start fresh** retain their existing behavior. Preset, selection, and schedule storage keys are unchanged.

**New in v1.11.1:** Corrected low-enrollment detection for the Course List **Enrollment** column: in a cell such as **15 / 25**, **15** is the enrolled count and **25** is capacity. Sections with **fewer than 16 enrolled students (0–15)** are highlighted, including those at 15; 16+ are not. Handles grouped/multi-row headers, alternate column labels, and responsive per-cell labels. Updates the Needed Courses summary and CSV shortfall to use **16**. Open seats and capacity alone are not treated as current enrollment. Saved presets and schedules use unchanged local storage keys and survive in-place extension updates. Locally tested with grouped headers, dynamic updates, CSV exports, and schedule-builder regression; Miami's live post-search layout remains unverified.

**New in v1.11.0:** Amber-highlight course sections with **fewer than 15 enrolled students**, using the website's explicitly reported **Enrollment** count (never open seats or capacity). Badges show how many students are still needed to reach 15. The new **Enrollment & needed courses** accordion lets you capture at-risk sections across multiple searches, track manually entered course codes, export a **Needed Courses CSV** with enrollment and shortfall, and **build a conflict-aware draft schedule** using sections already seen in Course List. The builder chooses at most one section per course and term, prefers low-enrollment sections while avoiding definite time/date conflicts, and leaves unavailable/conflicting requests pending. Needed lists are saved locally in a separate key and remain intact after schedule export. No additional permissions. Tested with local Chromium mock results and selected-course exports; the university's live result markup has not been directly tested.

**New in v1.10.3:** Better instructor coverage for selected-course Excel/CSV/PDF exports. The extension now opens **shared Show Details** controls under Course/Subject result groups (not only links beside individual sections), handles delayed details, and matches instructor names using each section's **CRN**. It also reads separate CRN/Instructor details tables, preserves names across searches, and provides **Find instructors (N)** beside the export checkboxes to resolve missing names before switching searches. Ambiguous details are not assigned to the wrong section. No additional permissions, and existing saved filters/schedules are unchanged. Tested locally in Chromium with 27 grouped sections, Subject-level disclosures and nested detail tables; the university's live results DOM could not be tested.

**New in v1.10.2:** Selected-course **Excel, CSV, and PDF** exports now include the instructor's name. When the Course List results table has no instructor field, a new **Instructor** column is appended after the original columns. The extension looks for names in the course's own result/details and, when necessary, tries **Show Details** on selected sections before exporting. Missing names remain blank with a warning rather than being guessed. Native university CSV downloads, custom filenames, saved schedules, and printing remain unchanged. Local simulated-browser tests passed; the live university results page has not been verified.

**New in v1.10.1:** Added **Download Course List CSV** in the Select & export courses accordion. This directly uses the university site's existing Export to CSV button for the **current search** with no checkbox selection required. The university site chooses CSV rows/columns and filename. The separate **checked-course CSV** option, its custom filename, Excel/PDF, schedule builder, and saved presets remain unchanged. Local browser tests passed; live post-search UI has not been verified.

**New in v1.10.0:** Save and load multiple named draft schedules, print the **Monday–Friday visual calendar** to a separate PDF, and see conflict-aware alternative sections from Course List searches viewed in this browser. Exported selected-course and schedule tables now keep **all original columns together on one page wide**, but allow **extra pages vertically for additional rows**. PDF repeats column headings on each page; Excel prints one page wide with automatic height and repeating header rows. Exporting a schedule clears only the working draft; saved named schedules remain available.

**New in v1.9.1:** Give downloaded selected-course, schedule, or preset-backup files a custom filename. Excel and PDF export a **single-page print layout** while preserving the original source columns and selected rows. Excel uses landscape Fit to One Page; PDF creates one landscape page and uses a larger PDF page size for larger selections. CSV retains the complete data but has no print settings. Saved filters and the five-day visual calendar remain available.

**New in v1.9.0:** A visual Monday–Friday schedule with 30-minute calendar lines (8 AM–9 PM), color-coded course blocks, date-aware conflict indicators, and asynchronous/TBA classes listed below the calendar. Use **Expand width** to see all five weekdays in a wider docked panel without covering the page. Existing saved presets and exported schedule behavior are preserved.

Chrome/Edge extension for [Miami University's Course List](https://www.apps.miamioh.edu/courselist/). Adds a docked and collapsible side panel for saved search filters, built-in major/minor and modality selections, course-row checkboxes, and Excel/CSV/PDF exports.

**Schedule Builder:** Assemble a schedule across multiple searches, using the **far-right results column** for meeting days, times, and calendar dates. It flags potentially conflicting sections when the same days and times overlap within overlapping meeting-date ranges (including sprint courses). Missing meeting dates are marked for verification. **Print 5-day PDF** keeps the draft and course checkboxes. Table exports in **Export schedule & start fresh** clear the draft after a successful save; saved presets remain intact.

### Install or update

1. Download and extract the ZIP above.
2. Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, and choose **Load unpacked**.
3. Select the extracted `Miami_Course_List_Lightweight` folder containing `manifest.json`.
4. Open or refresh the Course List website.

To update without losing presets, **replace the files in your currently loaded extension folder**, then reload the extension on the Extensions page. You may also export a preset backup first. Detailed instructions and feature documentation are inside the ZIP's `README.md`.

[Previous version v1.11.1](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_1.zip) · [Previous version v1.11.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_11_0.zip) · [Previous version v1.10.3](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_3.zip) · [Previous version v1.10.2](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_2.zip) · [Previous version v1.10.1](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_1.zip) · [Previous version v1.10.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_10_0.zip) · [Previous version v1.9.1](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_9_1.zip) · [Previous version v1.9.0](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_9_0.zip) · [v1.8.2](https://github.com/BluehatTom/Extensions/raw/refs/heads/main/Miami_Course_List_Lightweight_v1_8_2.zip)

*Earlier releases passed local browser tests. The v1.11.2 patch passed JavaScript syntax and focused production-module state tests with simulated storage, checkboxes, and file saving. Native browser rendering and the live Miami page were not tested for this patch.*
