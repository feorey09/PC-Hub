<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong></p>

<h1 align="center">PC Hub 3.4.4 — Windows app inventory and duplicate installer cleanup</h1>
<p align="center"><strong>Which apps take up the most disk space?</strong><br>Review large Windows apps and games, check what unfamiliar components do and find identical installers in Downloads.</p>
<p align="center">
<a href="https://raw.githubusercontent.com/feorey09/PC-Hub/main/PC-Hub-3.4.4-win-x64.zip"><strong>↓ Download for Windows x64 · ZIP · 480 KiB</strong></a> &nbsp; · &nbsp; <a href="./SHA256SUMS.txt">SHA-256</a><br>
<a href="https://feorey09.github.io/PC-Hub/">Website (Russian)</a> &nbsp; · &nbsp; <a href="https://github.com/feorey09/PC-Hub/releases/tag/v3.4.4">Release notes and files</a><br>
Windows 10 / 11 x64 &nbsp; · &nbsp; Русский / English &nbsp; · &nbsp; Portable
</p>

**Free to use, no account required.** Extract the whole ZIP. This build is unsigned. [Verify the download](#verify-the-download).

![PC Hub 3.4.4 in demo mode](./demo-en.png)

**Try it first.** Explore the demo without an account or AI subscription. Marking an app for removal only adds it to a list.

**New in 3.4.4** · See the largest apps and games directly on the overview. Once you mark an item, select a group to open its filtered catalog in one click.

## Where to start

| Goal | First step |
| --- | --- |
| See which apps take up space | Look at the largest apps and games on the home screen. Sizes may be estimates. |
| Decide whether to remove a program | Read the warnings on its catalog card. If dependencies are unclear, mark it for review. |
| Clean up duplicate installers | Check the PC and confirm which copy will stay in Downloads. |

## Find duplicate installers in Downloads

1. Extract the entire ZIP and run **PC-Hub → PC Hub.exe**. The first screen shows sample data. Choose **Настройки → Язык → English** if needed.
2. Select **Check PC** on the overview. PC Hub refreshes the catalog and compares installers directly in your default Downloads folder.
3. Review the file that stays, uncheck any copies you want to keep, then select **Recycle…**. Confirm once for the group.
4. Use **Restore files** before closing PC Hub. Later, use the Windows Recycle Bin until it is emptied.

![Cleanup plan with sample files](./plan-en.png)

**Why these files?** Copies match in both size and SHA-256. PC Hub checks them again before moving them. Matching names alone are insufficient. Moving files to the Recycle Bin does not itself free disk space.

The check covers EXE and MSI files with installer-like names, up to 1 GiB per file, 2 GiB per comparison pass and 100 files per batch. Subfolders are excluded. An empty plan means no eligible copies were found within these limits.

## Review your programs

Open **Catalog** and select an app to see what it does. Review your choices in **My lists**. Marks never uninstall anything. Press **Ctrl+Z** in the catalog to undo the last mark.

## Inside the catalog

| Find large apps | Check one app |
| --- | --- |
| [![Catalog with sample games and utilities](./catalog-en.png)](./catalog-en.png) | [![App details and risks](./card-en.png)](./card-en.png) |
| Use **Filters & view** to sort or switch layouts. Select cards to reveal group actions. | Check what the suggestion is based on. Review the search terms before opening Google. |

## How to uninstall an app

Open its catalog card and click **Check and uninstall…**. Confirm the name, version, publisher and path. Back up important data before starting the standard uninstaller. Undoing a mark cannot restore an app.

For a **Keep** entry, look for **Removal options…**. If the wizard is unavailable, use Windows Settings or the game launcher. Avoid deleting folders manually.

## More tools

| View | What you can do |
|---|---|
| System → Startup | Click an entry for details. Changes apply at next sign-in. Shared entries need administrator approval. Protected entries are read-only. |
| History | Compare catalog snapshots. A missing entry alone does not prove removal. |
| Updates | Check for updates via WinGet and confirm supported packages individually. **Refresh catalog** only rescans the inventory. |
| System → Performance | See up to five minutes of activity. Review and copy hardware specs under **My computer → Text for AI**. |

**Ctrl+K** opens search. **Ctrl+B** collapses the sidebar.

Switch languages in **Settings → Language**. Hover over the cat for a little surprise. You can hide it in Settings.

<details>
<summary><strong>How we checked two installations of one game</strong></summary>

The personal build showed two entries for the same game on our home PC. We compared folders and launchers. Each copy was used with a different account, so we kept both. The public build might see only one copy. Check your launcher libraries too.

The same principle applies to runtimes. Different games may need different versions of Microsoft Visual C++. Matching names alone cannot establish that an item is redundant.

</details>

<details>
<summary><strong>A question to send with a shortlist</strong></summary>

> Group related components. Explain what each group does, what might break if I remove it and what to check manually. Tell me what information is missing. Do not treat matching names as proof of duplication. Do not remove anything.

</details>

<details>
<summary><strong>Data sources and limitations</strong></summary>

- The catalog uses installed software records from Windows and local Steam library manifests. Some portable apps, Store packages and games from other launchers may be missing.
- Sizes reported by Windows and Steam are estimates and may overlap. Windows reports available drive space.
- Recommendations use local rules. PC Hub cannot tell how often you use each app or verify every dependency.
- **History** compares identifiers, versions and sizes. The profile keeps up to ten scans with changes and up to 30 dates of free-space history.

</details>

## Verify the download

Run `Get-FileHash .\PC-Hub-3.4.4-win-x64.zip` in PowerShell from the download folder. Compare SHA-256 with the [published checksum](./SHA256SUMS.txt). If they differ, do not launch the app. A matching hash confirms the file matches the published archive. It does not replace a digital signature.

## Updates and privacy

Choose **Catalog → Filters & view → Backup…** and save your marks as JSON. Check for PC Hub updates in **Updates** and download the new ZIP. Close the app and extract the archive to a separate folder. The public edition stores preferences in `%LOCALAPPDATA%\PC Hub Public\WebView`.

The catalog stays on your PC. Version checks contact GitHub and app update checks use WinGet. Review Google queries before sending and remove private information before sharing lists.

Requires .NET Framework 4.8 and [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The build is unsigned. If Windows blocks it, keep protection enabled.

## Help improve PC Hub

[Suggest an improvement](https://github.com/feorey09/PC-Hub/issues/new?template=idea.md) · [Report a bug](https://github.com/feorey09/PC-Hub/issues/new?template=bug.md) · [Browse issues](https://github.com/feorey09/PC-Hub/issues)

A few sentences are enough. What were you trying to do? Which step or explanation got in the way? For a misclassified app, include its public name and what the card said.

**Created by [Kirill · @feorey09](https://github.com/feorey09)** with AI assistance. When reporting an issue, include your Windows version and steps to reproduce it. Keep private paths, passwords and full catalogs out of reports.

---

<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong> &nbsp; · &nbsp; <a href="./llms.txt">AI reference</a> &nbsp; · &nbsp; <a href="https://github.com/feorey09/PC-Hub/issues">Report an issue</a></p>
