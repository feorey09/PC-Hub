<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong></p>

<h1 align="center">PC Hub</h1>
<p align="center"><strong>Which apps should you keep?</strong><br>Sort Windows apps and Steam games by size, flag unfamiliar items and estimate how much space you could reclaim.</p>
<p align="center">
<a href="https://raw.githubusercontent.com/feorey09/PC-Hub/main/PC-Hub-2.6-win-x64.zip"><strong>⬇ Download PC Hub 2.6 · ZIP</strong></a> &nbsp; · &nbsp; <a href="./SHA256SUMS.txt">SHA-256</a><br>
Windows 10 / 11 x64 &nbsp; · &nbsp; Русский / English &nbsp; · &nbsp; Portable
</p>

![PC Hub demo with fictional applications](./demo.png)

## Try it in a minute

1. Extract the entire ZIP and run **PC-Hub → PC Hub.exe**. Select **Настройки → Язык / Language → English**. Try the fictional demo without an account, Codex or a subscription.
2. Click **Show my PC** and sort the catalog by size. Open an unfamiliar app and check its publisher and location.
3. Mark it **Keep**, **To review** or **For removal**. Find your decisions in **My lists** or export a TXT shortlist.
4. Open **Storage → Cleanup plan**. Version 2.6 shows which entries count towards the estimate and which need review. Check folders separately. They may still contain mods or saves.

> [!IMPORTANT]
> Marks never delete files. Space estimates are approximate. Two entries for the same game may belong to different accounts.

## How to uninstall an app

Open its catalog card and click **Check and uninstall…**. Confirm the name, version, publisher and path. Back up important data before starting the standard uninstaller. Undoing a mark cannot restore an app.

For a **Keep** entry, look for **Removal options…**. If the wizard is unavailable, use Windows Settings or the game launcher. Avoid deleting folders manually.

## More tools

| View | What you can do |
|---|---|
| Startup | Click an entry for details. Changes apply at next sign-in. Shared entries need administrator approval. Protected entries are read-only. |
| History | Compare catalog snapshots. A missing entry alone does not prove removal. |
| Updates | Check for updates via WinGet and confirm supported packages individually. **Refresh catalog** only rescans the inventory. |
| Performance | See up to five minutes of activity. Review and copy hardware specs under **My computer → Text for AI**. |

**Ctrl+K** opens search. **Ctrl+B** collapses the sidebar.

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

Back up your marks to JSON. Check for PC Hub updates in **Updates** and download the new ZIP. Close the app and extract the archive to a separate folder. The public edition stores preferences in `%LOCALAPPDATA%\PC Hub Public\WebView`.

The catalog stays on your PC. Version checks contact GitHub and app update checks use WinGet. Review Google queries before sending and remove private information before sharing lists.

Requires .NET Framework 4.8 and [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The build is unsigned. If Windows blocks it, keep protection enabled.

**Created by [Kirill · @feorey09](https://github.com/feorey09)** with AI assistance. When reporting an issue, include your Windows version and steps to reproduce it. Keep private paths, passwords and full catalogs out of reports.

---

<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong> &nbsp; · &nbsp; <a href="./llms.txt">AI reference</a> &nbsp; · &nbsp; <a href="https://github.com/feorey09/PC-Hub/issues">Report an issue</a></p>
