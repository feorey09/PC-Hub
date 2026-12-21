<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong></p>

<h1 align="center">PC Hub 3.3</h1>
<p align="center"><strong>Which Windows apps should you keep?</strong><br>See what takes up space, check what an unfamiliar app does and make three lists.<br><b>Keep · To review · For removal</b></p>
<p align="center">
<a href="https://raw.githubusercontent.com/feorey09/PC-Hub/main/PC-Hub-3.3-win-x64.zip"><strong>↓ Download for Windows x64 · ZIP · 459 KB</strong></a> &nbsp; · &nbsp; <a href="./SHA256SUMS.txt">SHA-256</a><br>
Windows 10 / 11 x64 &nbsp; · &nbsp; Русский / English &nbsp; · &nbsp; Portable
</p>

![PC Hub 3.3 in demo mode](./demo-en.png)

**Try it first.** Explore the demo without an account or AI subscription. Marking an app for removal only adds it to a list.

### New in 3.3

- **Clean up Downloads.** Move multiple installers to the Recycle Bin with one confirmation. No need to mark them for removal first.
- **History → Bin and uninstalls.** Search by name to see confirmed actions performed through PC Hub.
- **Automatic refresh.** The catalog refreshes once after a batch finishes.
- **Games.** Add a shortcut by selecting a trusted game executable. Removing a shortcut leaves the game installed.

<details>
<summary><strong>How to recycle installers and restore them</strong></summary>

Open Storage → Cleanup plan → Choose installers… and select one or more Setup or Installer files in Downloads. Check the paths and confirm the batch. Installed apps stay in place. Restore files from the result window during this session or use Restore in the Windows Recycle Bin later. Emptying the bin removes this option.

Disk space is reclaimed when the bin is emptied. Uninstalling an app is a separate action. The Recycle Bin cannot undo an uninstall.

![Activity history with fictional examples](./history-en.png)

</details>

## Your first five apps

1. Extract the entire ZIP and run **PC-Hub → PC Hub.exe**. The first screen uses fictional apps. No installation, account or AI subscription is required.
2. Select **Show my PC**. In **Overview**, select **Review apps** to review up to five entries at a time. If you see **Open catalog**, pick a card yourself.
3. Choose **Keep**, **To review** or **For removal**. If in doubt, save it for later. Undo your last mark in **Catalog** with **Ctrl+Z**.
4. Open **My lists** to revisit your decisions or export a TXT shortlist. **Storage → Cleanup plan** shows what counts towards the estimated size.

> [!IMPORTANT]
> Marks never uninstall anything. Removing an app requires a separate confirmation. The size estimate can include overlapping entries.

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

## Updates and privacy

Choose **Catalog → Filters & view → Backup…** and save your marks as JSON. Check for PC Hub updates in **Updates** and download the new ZIP. Close the app and extract the archive to a separate folder. The public edition stores preferences in `%LOCALAPPDATA%\PC Hub Public\WebView`.

The catalog stays on your PC. Version checks contact GitHub and app update checks use WinGet. Review Google queries before sending and remove private information before sharing lists.

Requires .NET Framework 4.8 and [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The build is unsigned. If Windows blocks it, keep protection enabled.

**Created by [Kirill · @feorey09](https://github.com/feorey09)** with AI assistance. When reporting an issue, include your Windows version and steps to reproduce it. Keep private paths, passwords and full catalogs out of reports.

---

<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong> &nbsp; · &nbsp; <a href="./llms.txt">AI reference</a> &nbsp; · &nbsp; <a href="https://github.com/feorey09/PC-Hub/issues">Report an issue</a></p>
