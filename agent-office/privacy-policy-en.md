# CozyBusy Privacy Policy

**Effective date: 2026-12-28**

---

**Operator:** GoWeAre · **Contact:** go.we.are.official@gmail.com

CozyBusy ("the app") is a Windows and Mac app that runs only on your computer. The operator does not collect, transmit, or sell your personal data through the app.

**What the app reads.** Local session logs of the AI coding tools you connect: Claude Code, Codex, Antigravity, Gemini CLI, OpenCode and Cursor (project names, task status, timestamps, request and tool activity, usage) to show them on screen and in notifications. Original logs are never modified and the app does not call any AI model. Files in a session's working folder are read only when you request a preview.

**Project schedules and Git records.** For the schedule screen, the app reads `SCHEDULE.md` in the project folders named in your session logs and uses local Git to check whether that file has been committed and pushed. It also reads local Git push records to show the number of pushes per day. It does not connect to remote repositories. The app changes `SCHEDULE.md` only when you edit the schedule or turn on automatic recording, and adds a short guide to `AGENTS.md` and `CLAUDE.md` only when you choose to add it.

**Work window information.** The app reads window information to link, open and arrange your work windows, and to skip a completion notification for work you are already viewing. On Windows, it checks the titles and program names of open windows to pick out supported IDE and terminal windows, and does not keep information about other windows. On Mac, it reads the titles of supported IDE and terminal windows only if you grant the Accessibility permission. Arranging windows also uses their positions and sizes. A window link stores only the window and process numbers and the program start time, not the window title. The app does not capture window contents, and none of this is sent to the operator.

**What is stored on your computer.** Connected folder paths, floor layout, display and notification settings, session nicknames and notes, window links, and office decoration progress are stored in `%LOCALAPPDATA%\AgentOffice` on Windows and `~/Library/Application Support/AgentOffice` on Mac. On Mac, macOS keeps display settings and caches in `~/Library/WebKit/com.goweare.agentoffice` and `~/Library/Caches/com.goweare.agentoffice`. None of this is sent to the operator.

**Data sharing.** The app contains no analytics, advertising, account server, or log upload. The UI and collector communicate only on this computer (127.0.0.1). Windows, macOS, Microsoft Store, Steam, WebView2, and each AI coding tool handle data under their own policies.

**Optional save sync.** When Steam Cloud is enabled or you select a synced folder such as OneDrive, that sync client (Steam, OneDrive, etc.) transfers a shared save file. It contains office and pet names, display language, lighting and theme, staff, user and pet appearance, owned furniture, lobby decoration, layout presets, life progress, and album names. Raw session logs, project paths, project-specific floor decoration, session nicknames and notes, and window links are not included. Transfer and retention follow each provider's policy; the operator does not receive your save file. Disconnecting sync or deleting the data on your computer does not delete copies already uploaded to the cloud.

**Mac App Store version.** This version runs in the macOS sandbox and reads files only in folders you allow in the folder selection window. It saves that permission on your computer so it can read them the next time it runs. It does not read window information from other apps and has no window linking, opening or arranging and no save sync. Settings, progress and caches are stored in the app's own folder, `~/Library/Containers/com.goweare.cozybusy`, instead of the Mac folders listed above. This folder can remain after you delete the app; to remove the data as well, quit the app completely from the menu bar and delete this folder.

**Deletion.** Uninstalling the Microsoft Store app removes its package-local storage, but a `%LOCALAPPDATA%\AgentOffice` folder created by an earlier ZIP version can remain. For the Steam or ZIP version on Windows, fully exit the app and delete the `%LOCALAPPDATA%\AgentOffice` folder to remove the data it created. On Mac, quit the app completely from the menu bar and delete the `~/Library/Application Support/AgentOffice`, `~/Library/WebKit/com.goweare.agentoffice` and `~/Library/Caches/com.goweare.agentoffice` folders. If the data folder remains, reinstalling as the same user keeps your progress. Original session logs are not deleted and are managed by each coding tool.

**Contact.** Feedback you email us is used only to respond and is deleted on request. Please do not send raw session logs, API keys, or full paths.

**Changes.** If a feature ever requires sending data off your computer, this policy will be updated first and the app will ask for consent.
