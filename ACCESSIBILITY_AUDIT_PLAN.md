# Accessibility Audit Plan --- AI Connect

**Repository:** https://github.com/tensorpass/aiconnect\
**Claimed issue:** https://github.com/tensorpass/aiconnect/issues/880\
**Deadline:** December 29, 2026\
**Goal:** Complete a truthful screen-reader audit of the AI Connect
modules, document results, report confirmed defects separately, and
contribute any appropriate fixes.

------------------------------------------------------------------------

## 1. Rules for this contribution

1.  Read `CONTRIBUTING.md` and the full description of issue #880 before
    changing code.
2.  Follow the repository's current setup, testing, branch, commit,
    pull-request, disclosure, and review requirements. If this plan
    conflicts with repository instructions, the repository instructions
    take priority.
3.  Do not claim a test passed unless it was actually performed.
4.  Do not invent screen-reader announcements, defects, screenshots,
    test results, or fixes.
5.  Do not automatically modify accessibility behavior before recording
    the baseline audit. First observe and document; then propose a
    focused fix.
6.  Keep the work scoped to issue #880. Avoid unrelated refactors,
    formatting changes, dependency upgrades, or redesigns.
7.  Keep all user-facing instructions clear and actionable. Explain
    exactly what I should do, what I should listen/look for, and what
    information I should report back.
8.  Do not mention the name of any coding assistant in source files,
    comments, branch names, or commit messages. **Important:** if
    repository contribution rules require disclosure of AI-assisted work
    in the pull-request description or another designated place, follow
    those rules honestly. Do not conceal required disclosures.

## 2. First task: inspect the repository

Before making changes:

-   Read `CONTRIBUTING.md`, especially the issue-claim and pull-request
    sections.
-   Read issue #880 and identify its acceptance criteria.
-   Inspect `package.json` and identify the actual scripts and supported
    Node.js version.
-   Identify the five modules named by the issue: `panel`, `popup`,
    `inline`, `page`, and `search`.
-   Locate their routes, entry points, shared components, accessibility
    helpers, and existing tests.
-   Check the working tree with `git status`.
-   Do not overwrite or discard existing user changes.
-   Report the exact setup commands and test commands supported by the
    repository. Do not assume commands in this plan are authoritative if
    the repository says otherwise.

Create a short repository map for the five modules, including the file
paths that implement them.

## 3. Audit matrix

Maintain a checklist for every module and browser/screen-reader
combination. The required desktop combinations are:

-   macOS: Safari + VoiceOver.
-   Windows: Chrome or Firefox + NVDA.

Issue #880 also mentions TalkBack on Android. Determine from the issue's
acceptance criteria whether this is an additional requested report or a
required completion item. Do not mark it complete without an actual
Android/TalkBack test.

Modules:

-   [ ] Panel
-   [ ] Popup
-   [ ] Inline
-   [ ] Page
-   [ ] Search

Required user flows, where supported by the module:

-   [ ] Ask a question and follow the streamed answer.
-   [ ] Approve a tool call using the `?approval=ask` flow.
-   [ ] Attach a file using the `?attachments=1` flow.

For each combination, record: - Module and exact URL/route used. -
Operating system, browser, and screen-reader version. - Date tested. -
Whether the flow was completed. - What the screen reader actually
announced. - What was expected but not announced, if known. - Focus
order and whether focus moved unexpectedly. - Whether controls had
understandable names, roles, and states. - Whether dynamic/streamed
content was announced usefully without overwhelming the user. -
Reproduction steps for any suspected issue. - Evidence available
(screenshots, short recording, console output, or notes), while avoiding
sensitive content.

Do not assume that a visual issue is automatically a screen-reader
defect, or that every difference in announcement is a defect. Explain
the user impact.

## 4. macOS audit --- Safari + VoiceOver

Guide me through this phase one step at a time.

### Before testing

1.  Confirm the app runs locally using the repository's documented
    commands.
2.  Open the module route in Safari.
3.  Enable VoiceOver using the macOS VoiceOver shortcut or System
    Settings.
4.  Explain the basic VoiceOver navigation keys needed for the test. Do
    not assume I already know them.
5.  Confirm which module and flow we are testing before starting.

### For each module

1.  Start at the top of the page and navigate sequentially.
2.  Identify the page or dialog context.
3.  Navigate through headings, landmarks, links, buttons, form fields,
    menus, and interactive controls.
4.  Check that each control has a useful accessible name and that its
    role/state is conveyed.
5.  Operate the requested flow using the keyboard and VoiceOver.
6.  For streamed responses, listen for whether new content is announced
    at a useful time and whether announcements are duplicated or
    excessively verbose.
7.  For dialogs/popups, check focus entry, containment where
    appropriate, Escape/close behavior, and focus restoration.
8.  Record actual speech verbatim where practical. If uncertain, mark it
    as uncertain rather than guessing.
9.  Ask me to report observations before moving to the next module.

After the baseline pass, inspect relevant source code and correlate
observed behavior with implementation. Suggest the smallest safe fix,
explain it, and wait for my approval before applying it.

## 5. Windows audit --- Chrome or Firefox + NVDA

This phase will be performed on my separate Windows 10 computer; do not
require a Windows virtual machine on the Mac.

Guide me through: 1. Installing or updating NVDA from its official
source. 2. Confirming the browser and NVDA versions. 3. Cloning or
updating the same repository branch safely. 4. Installing dependencies
using the repository instructions. 5. Starting the local app and opening
the same module routes. 6. Repeating the same modules and flows used in
the VoiceOver pass. 7. Recording actual NVDA output, focus order,
control names/roles/states, and dynamic-content behavior. 8. Comparing
NVDA results with VoiceOver without assuming they must behave
identically.

If Windows 10 or a browser version creates a compatibility limitation,
record the exact limitation instead of silently substituting a different
environment.

## 6. Accessibility code review

After each baseline observation, inspect relevant code for issues such
as:

-   Missing or incorrect accessible names.
-   Incorrect roles, states, or properties.
-   Poor heading and landmark structure.
-   Keyboard-inaccessible controls.
-   Incorrect focus management in dialogs, popups, and menus.
-   Focus loss after actions or route changes.
-   Dynamic updates that are not announced appropriately.
-   Incorrect live-region usage or overly noisy announcements.
-   Form errors and validation feedback that are not programmatically
    associated.
-   Icon-only controls without accessible names.
-   Interactive elements implemented with non-semantic elements without
    suitable keyboard behavior.
-   Duplicate IDs or broken label/control relationships.

These are inspection prompts, not assumed defects. Confirm each
suspected defect through a reproducible test and explain its impact
before proposing a change.

## 7. Fix strategy

For each confirmed defect:

1.  Write a concise reproduction case.
2.  State the observed behavior and expected behavior.
3.  Identify the affected module and component.
4.  Propose the smallest appropriate change.
5.  Explain potential side effects.
6.  Wait for my approval before editing.
7.  Add or update an automated test when practical.
8.  Re-run relevant checks and manually retest with the affected screen
    reader.
9.  Keep unrelated fixes out of the PR.

Do not make broad accessibility changes across all modules just because
a shared component looks suspicious. Verify every affected usage.

## 8. Reports and GitHub issues

Prepare one separate report for each required screen-reader/browser
combination. Use this template:

### Accessibility test report

-   **Module:**
-   **Operating system:**
-   **Browser and version:**
-   **Screen reader and version:**
-   **Date tested:**
-   **Flow tested:**
-   **Result:** Completed / Blocked / Not tested

**Observed announcements**\
Record what the screen reader actually said.

**Expected behavior**\
Describe the expected behavior and why it matters.

**Problems found**\
List only reproducible, confirmed problems. Write "No confirmed issue
observed in this test" if appropriate.

**Reproduction steps**\
1.\
2.\
3.

**User impact**\
Explain how the issue affects a screen-reader user.

**Evidence**\
List available evidence or write "None".

**Limitations**\
Mention anything not tested or blocked.

For each confirmed defect, prepare a separate GitHub issue with: - A
clear, specific title. - Affected module and environment. -
Screen-reader/browser versions. - Reproduction steps. - Actual versus
expected behavior. - User impact. - Supporting evidence, if available.

Do not create duplicate issues. Search existing issues first. Do not
create issues for speculative problems.

## 9. Pull-request workflow

The claimed issue must be linked in the PR description using the exact
closing keyword and issue number required by the repository. For issue
#880, use:

`Fixes #880`

Before opening the PR: - Confirm the branch contains only work related
to this issue. - Review `git diff` and `git status`. - Run the
repository's required checks. - Ensure documentation reflects only tests
actually performed. - Ensure the PR description includes the required
contribution/AI-assistance disclosure if the repository asks for it. -
Do not claim Windows/NVDA or Android/TalkBack coverage until those tests
have actually happened. - A draft PR may be opened before the entire
audit is complete, but it must contain a real, reviewable contribution
and clearly state what remains incomplete.

The PR description should summarize: - Scope and purpose. - What was
tested, with exact environments. - Reports or confirmed fixes
included. - Checks actually run and their results. - Remaining work and
limitations. - `Fixes #880`. - Any disclosure required by
`CONTRIBUTING.md`.

Do not mark the PR ready for review until its required work and checks
are complete.

## 10. Progress tracker

Update this section as work happens. Never mark an item complete based
only on code inspection.

-   [ ] Repository instructions reviewed.
-   [ ] Repository structure mapped.
-   [ ] Local app runs on macOS.
-   [ ] VoiceOver + Safari audit completed for panel.
-   [ ] VoiceOver + Safari audit completed for popup.
-   [ ] VoiceOver + Safari audit completed for inline.
-   [ ] VoiceOver + Safari audit completed for page.
-   [ ] VoiceOver + Safari audit completed for search.
-   [ ] VoiceOver report prepared from actual observations.
-   [ ] Draft PR opened before December 29, 2026.
-   [ ] Local app runs on Windows.
-   [ ] NVDA + browser audit completed for panel.
-   [ ] NVDA + browser audit completed for popup.
-   [ ] NVDA + browser audit completed for inline.
-   [ ] NVDA + browser audit completed for page.
-   [ ] NVDA + browser audit completed for search.
-   [ ] NVDA report prepared from actual observations.
-   [ ] TalkBack requirement clarified and tested if required.
-   [ ] Confirmed defects filed as separate issues.
-   [ ] Approved fixes implemented and retested, if applicable.
-   [ ] Required repository checks completed.
-   [ ] PR updated and ready for review.

## 11. How to guide me

Work interactively, one practical step at a time:

1.  Tell me the exact next action to perform.
2.  Give me the command, URL, or keyboard interaction.
3.  Explain what I should see or hear.
4.  Ask me to report the result.
5.  Interpret my observation and update the checklist.
6.  If something is unclear, ask one focused question.
7.  Do not move ahead as if a test passed when I have not reported its
    result.

Start by inspecting the repository instructions and issue scope. Then
give me the safest Mac setup steps and identify the first module to
test. Do not make code changes until the baseline audit has been
recorded and I approve a specific fix.
