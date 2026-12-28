# QA-006 · User documentation test plan

## Prepare

Use a Windows 11 PC and the SHIELD Tablet K1, with the product branch that has QA-006 and QA-003. Clone it into a new folder. Keep a copy of `%LOCALAPPDATA%\ShieldBreaker` if it has files, and export the deck layout of the installed app. Use only disposable projects and files.

## Checks

Follow the pages in `docs/` as written. Note each step that needs knowledge that the page does not give.

# | Step | Expected | Result
---:|---|---|---
1 | Follow **Get started** from the clone to the first action. | The tablet shows **PC counter · 1** and **Added 1 on the PC**. | Pending
2 | Connect over Wi-Fi as **Get started** says. | **Wi-Fi · Connected**, without a cable. | Pending
3 | Follow **Arrange your deck**: a page, buttons, widgets, the theme, export and import. | Each name and result matches the page. | Pending
4 | Follow the contextual page example with Notepad. | The deck shows the page when Notepad is in front. | Pending
5 | Follow **PC actions**: a media key, a file, a script and a macro. | Each does what the page says. | Pending
6 | Follow **Projects**: add a project, Git status, VS Code, a task and its output, a local server. | Each name and result matches the page. | Pending
7 | Control a disposable Docker container from the tablet. | Start, stop and restart work as written. | Pending
8 | Open a WSL terminal from the tablet, with and without a selected project. | The terminal starts in the folder that the page names. | Pending
9 | Follow **AI agents** with Codex: a new session, a saved one, **Changes** and an approval. | The page matches what the tablet shows. | Pending
10 | Repeat step 9 with Claude Code. | The same. | Pending
11 | Cause a blocked action, a lost connection and a skipped configuration entry, and look them up in **Troubleshooting**. | Each message is on the page and the fix works. | Pending
12 | Start the pairing again as **Troubleshooting** says. | The tablet pairs and connects again. | Pending

## Restore

Remove the grants by closing the Host. Delete the disposable projects, container and files, put the copied configuration back and import the saved layout.
