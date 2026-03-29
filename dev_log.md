# Developer Log

## 2026-03-28T18:12:42-04:00
- Request: Add mandatory developer logging for agent decisions and steps.
- Actions: Updated AGENTS.md to require append-only dev_log.md entries with timestamp, actions, rationale, files changed, errors, and status.
- Decisions: Standardized log location at repository root for easy discovery.
- Files Modified: AGENTS.md
- Status: completed

## 2026-03-28T18:19:15-04:00
- Request: Read project instructions and implement a full camera mini-project report draft based on the existing plan.
- Actions:
  - Reviewed `AGENTS.md`, `README.md`, `project_lecture_transcript.md`, and the extracted MT9T031 datasheet pages needed for pins and timing.
  - Read the local Browserbase Fetch skill and used Browserbase Fetch for allowed web retrieval.
  - Resolved concrete candidate components for the FPGA, SDRAM, and USB bridge using Browserbase-fetched distributor/manufacturer pages and search results.
  - Drafted `camera_design_report_draft.md` with specification analysis, sensor background, controller interface tables, FSM, memory analysis, USB interface analysis, BOM, and references.
- Decisions:
  - Chose a conservative architecture: MT9T031 + Spartan-6 FPGA + 128 Mbit SDR SDRAM + FT2232HL USB bridge.
  - Used continuous sensor readout instead of snapshot mode to keep the baseline FSM and timing story simpler.
  - Stored 10-bit pixels in 16-bit SDRAM words to simplify controller design, accepting lower frame count in exchange for simpler logic.
  - Marked BOM prices as budgetary estimates where accessible live pages exposed specs but not static single-unit pricing.
- Files Modified:
  - `camera_design_report_draft.md`
  - `dev_log.md`
- Errors Encountered:
  - A Browserbase Fetch call for one FTDI Digi-Key regional product page returned a `403` anti-bot challenge page, so exact price was not taken from that page.
  - Some Digi-Key product pages exposed detailed product metadata but not a readily accessible static unit-price table in the fetched HTML.
- Status: completed

## 2026-03-28T18:32:09-04:00
- Request: Revise the camera report to support a more robust feature set and add a portable LiPo-powered variant if it still fits the budget.
- Actions:
  - Re-read the current report draft, prompt transcript, and original prompt images to confirm that battery power is not explicitly required by the assignment.
  - Used Browserbase Fetch search results to gather feasibility evidence for a single-cell LiPo charger (`MCP73831` class), a small LiPo battery, and low-voltage regulator options.
  - Revised `camera_design_report_draft.md` to add burst capture, a `3-second` self-timer, post-capture demosaicing, an expanded FSM, updated memory and upload behavior, and a bounded portable-power section.
  - Updated the BOM to show both the core graded camera total and the battery-enabled variant total.
- Decisions:
  - Kept the existing memory part `MT48LC8M16A2P-7E:G TR` and PC interface `FT2232HL` as locked design choices for teammate dependencies.
  - Excluded digital zoom and JPEG-style compression to avoid excessive controller and throughput complexity.
  - Treated demosaicing as a deferred post-capture processing step so the sensor-to-SDRAM path remains the real-time critical path.
  - Included the LiPo power subsystem as a realistic enhancement because the estimated total still remains below the `$200` budget cap.
- Files Modified:
  - `camera_design_report_draft.md`
  - `dev_log.md`
- Errors Encountered:
  - No new blocking Browserbase Fetch failures occurred during the revision pass; some results remained snippet-level rather than full static pricing pages, so portable-power costs are still budgetary estimates.
- Status: completed

## 2026-03-28T18:37:57-04:00
- Request: Remove revision/draft framing from the report and make it read as a self-contained final document with enough context for inspection.
- Actions:
  - Searched the report for wording such as `draft`, `revised`, `baseline`, and similar comparative framing.
  - Rewrote the title, project overview, power description, capture-method section, and several explanatory sentences so the report presents itself as a standalone architecture report instead of a revision to a prior document.
  - Preserved the technical content, part selections, and budget analysis while changing the narrative tone and context framing.
- Decisions:
  - Kept the same file path and technical structure so references and existing work remain stable.
  - Removed comparative wording wherever it implied the reader had seen an earlier version of the report.
- Files Modified:
  - `camera_design_report_draft.md`
  - `dev_log.md`
- Errors Encountered:
  - No errors encountered.
- Status: completed

## 2026-03-28T19:15:19-04:00
- Request: Check all PDF files in the repository, rename them for easier navigation, and assess whether any additional documents are still needed to complete the report.
- Actions:
  - Inventoried all top-level PDF files and checked their titles/page counts using `pdfinfo`.
  - Sampled only the first few pages of the large PDFs to index their contents without loading the entire documents into context.
  - Identified the previously unclear `battery_Datasheet.pdf` as a PKCELL 3.7V 500mAh LiPo battery datasheet.
  - Renamed the PDF files to a consistent, descriptive naming scheme for easier later reference.
- Decisions:
  - Kept both product-page PDFs and manufacturer datasheets where both are useful: one for specs/pricing, the other for technical behavior.
  - Determined that the current document set is sufficient to complete the report at a strong level.
  - Treated any future request for `UG385`-style package-level FPGA pin mapping as optional refinement rather than a required dependency.
- Files Modified:
  - Renamed PDF files in the repository root for clarity.
  - `dev_log.md`
- Errors Encountered:
  - No errors encountered.
- Status: completed

## 2026-03-28T20:06:29-04:00
- Request: Revise the camera report using the additional local PDFs and archived part listing so the report is complete and accurate without guessed component data.
- Actions:
  - Re-read the current report and replaced the earlier budget placeholders with exact sourced values from the local FPGA, memory, FT2232HL, charger, regulator, battery, and archived sensor files.
  - Checked the MT9T031 extracted datasheet pages again to resolve the `DOUT[9:0]` versus `DOUT[11:0]` inconsistency and updated the report to explain why the design uses a 10-bit bus.
  - Renamed the archived sensor markdown file to `mt9t031c12stc_dp_lixinc_product.md` for consistency.
  - Revised the report sections for the controller, SDRAM choice, USB interface, portable power option, BOM, requirement table, and references so they cite only information supported by the local source set.
- Decisions:
  - Kept the camera feature set aligned with the team discussion: burst capture, `3-second` self-timer, and post-capture demosaicing only.
  - Treated the sensor as the `MT9T031` family with exact procurement variant `MT9T031C12STC-DP`, using the archived listing for unit price and explicitly noting the obsolete DigiKey status as a procurement risk.
  - Treated the memory selection at the `MT48LC8M16A2` family level because the originally identified `MT48LC8M16A2P-7E:G TR` listing is obsolete; used the same-family priced substitute `MT48LC8M16A2P-6A:L TR` in the BOM.
  - Kept the portable power section bounded and exact by naming the concrete LiPo battery, charger, `3.3 V` buck-boost regulator, and `1.2 V` buck regulator from the local source files.
- Files Modified:
  - `camera_design_report_draft.md`
  - `dev_log.md`
- Files Renamed:
  - `image-sensors-camera_07854323_MT9T031C12STC-DP.md` -> `mt9t031c12stc_dp_lixinc_product.md`
- Errors Encountered:
  - One attempted Browserbase Fetch search for a live MT9T031 price was not approved, so the revision was completed using only the local repository files and the archived sensor listing added by the user.
- Status: completed

## 2026-03-28T20:14:04-04:00
- Request: Fact-check `camera_design_report_draft.md` against the assignment prompt images, lecture transcript, and local datasheets/product PDFs, with high emphasis on accuracy and requirement coverage.
- Actions:
  - Read `CSD MiniProject Spring 2026_page-0001.jpg`, `CSD MiniProject Spring 2026_page-0002.jpg`, and `project_lecture_transcript.md` to extract the actual assignment requirements and report-template expectations before reviewing the draft.
  - Re-read `camera_design_report_draft.md` in full and checked its section structure, self-assessment table, and cited component choices against the prompt requirements.
  - Cross-checked the draft's sensor claims against the local extracted MT9T031 datasheet pages, especially resolution, pinout, output timing, and windowing support.
  - Cross-checked the FPGA, SDRAM, USB bridge, charger, regulator, and battery claims against the local PDFs using `pdftotext` searches and targeted excerpts.
  - Verified specific risk areas including FT2232H synchronous FIFO constraints and Spartan-6 supply requirements to identify incomplete or misleading statements.
- Decisions:
  - Treated this task as a review/fact-check, not an automatic rewrite, because the user asked for validation first.
  - Separated findings into two categories while reviewing: missing assignment-required content and technically inaccurate or incomplete claims.
  - Considered prompt compliance as important as datasheet correctness, because the user explicitly asked whether the draft includes the required information.
- Files Modified:
  - `dev_log.md`
- Errors Encountered:
  - No errors encountered.
- Status: completed

## 2026-03-28T20:27:00-04:00
- Request: Initialize a Git repository in the current directory and push it to the user's GitHub account as a public repository.
- Actions:
  - Reviewed `AGENTS.md` to confirm repository-specific constraints and the required append-only developer logging workflow.
  - Verified that the current directory was not already a Git repository and checked the configured Git identity.
  - Confirmed the workspace contents and checked file sizes to ensure no file exceeded GitHub's 100 MB per-file limit before creating the initial commit.
  - Checked GitHub CLI authentication status and found that the saved `github.com` token is invalid, which prevents remote repository creation and push at this time.
  - Prepared to initialize the local repository and make the initial commit so the remaining blocked step is limited to GitHub authentication and push.
- Decisions:
  - Use the directory name `cda_miniproject` as the default repository name unless the user requests a different public repo name.
  - Proceed with local repository initialization and first commit despite the remote-auth block, because that preserves useful progress and isolates the remaining dependency to GitHub login.
- Files Modified:
  - `dev_log.md`
- Errors Encountered:
  - `gh auth status` reported that the token in `/home/rice/.config/gh/hosts.yml` is no longer valid.
- Status: blocked
- Next Action: Re-authenticate GitHub CLI with `gh auth login -h github.com`, then create the public remote repository and push branch `main`.
