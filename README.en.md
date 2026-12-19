<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong></p>

<h1 align="center">PC Hub</h1>
<p align="center">
  <strong>Windows apps, Steam games and startup settings in one place.</strong><br>
  Windows 10 / 11 · x64 · Portable · Russian interface
</p>
<p align="center">
  <a href="https://github.com/feorey09/PC-Hub/raw/main/PC-Hub-1.9-win-x64.zip"><strong>↓ &nbsp; Download PC Hub 1.9 (ZIP)</strong></a>
  &nbsp; · &nbsp; <a href="./SHA256SUMS.txt">SHA-256</a>
</p>
<p align="center">
  <a href="#start">Quick start</a> &nbsp; · &nbsp; <a href="#remove">Uninstall an app</a> &nbsp; · &nbsp; <a href="#startup">Startup</a> &nbsp; · &nbsp; <a href="#privacy">Privacy</a>
</p>

![PC Hub 1.9 with sample apps and a fictional X drive](./demo.png)

<a name="start"></a>
## Quick start

1. **Extract the ZIP.** Right-click the archive and select **Extract All**. Open the `PC-Hub` folder and run `PC Hub.exe`. Keep the `ui` folder and DLL files alongside it.
2. **Click Показать мой ПК (Show my PC).** The first screen uses sample apps and a fictional X drive. Demo decisions are separate from yours. The Performance page shows real CPU and memory readings even in the demo.
3. **Press Ctrl+K** and type an app name. Open its card to compare the publisher, version and folder. If unsure, choose **Проверить** (Review). Find it later under **Мои списки** (My lists).

No Codex account, subscription or AI service is required. You need .NET Framework 4.8 and [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). This build is unsigned. If Windows blocks it, keep your security settings in place.

<a name="remove"></a>
## Where is the uninstall button?

**Каталог** (Catalog) → app name → **Управление программой** (Manage app) → **Проверить и удалить…** (Check and uninstall).

> [!IMPORTANT]
> **К удалению** (Marked for removal) only adds an item to a list. Back up important data before starting an uninstaller. Undoing a mark cannot restore an uninstalled app.

| What you see | Next step |
|---|---|
| **Проверить и удалить…** (Check and uninstall) | Check the name, version, publisher and path. Confirm only if the wizard matches the app you intend to remove. |
| **Оставить** (Keep) | If available, click **Параметры удаления…** (Removal options) to reveal the check button. This preserves your mark. |
| **Приложения Windows** (Windows apps) but no wizard | Click **Скопировать название** (Copy name). Open the Windows app list and match the exact name, publisher and version. |
| **Только отметка** (Mark only) or no management section | Switch from the demo to your own PC. Manage games through their launchers. Protected or unconfirmed items may have no direct action. Avoid deleting folders manually. |

**After closing the wizard**, return to PC Hub. It checks the Windows entry. If needed, click **Проверить результат** (Check result), then **Обновить** (Refresh). If you cancelled in the wizard, choose **Я отменил мастер** (I cancelled the wizard). A missing entry does not prove that profiles, saves or shared files are gone.

<a name="startup"></a>
## Startup

Open **Автозагрузка** (Startup) → **Можно менять** (Editable), find the app and confirm the toggle. This takes effect at your next Windows sign-in. Apps already running stay open.

- You can undo the most recent change until you close PC Hub.
- For other entries, use **Открыть в Windows** (Open in Windows). The list covers only some Windows startup mechanisms.
- In **Настройки** (Settings), you can make Startup the first screen or disable rechecking when you return.

## Useful shortcuts

| Goal | How |
|---|---|
| Make more room | **Ctrl+B** collapses the menu to icons. Press again to restore the labels. |
| Find large apps | Open **Хранилище** (Storage) or select **Сначала крупные** (Largest first) in the catalog. |
| Understand a recommendation | Click **?** next to it to see the reasoning and possible consequences. |
| Review a list | Choose **Мои списки → Разобрать по одной** (My lists → Review one at a time). Start with **!** warnings. |
| Mark a group | Filter by category and tick the boxes. **Выбрать все** (Select all) includes every page of the filtered results. |
| Back up decisions | **Каталог → Копия…** (Catalog → Backup) saves marks and stars as JSON. Only matching entries can be restored. |
| Ask for advice | Choose **Мои списки → Поделиться списком… → Проверить** (My lists → Share list → Review). Remove personal details before copying the text or saving a TXT file. |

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
- **Изменения** (Changes) compares identifiers, versions and sizes. The profile keeps up to ten scans with changes and up to 30 dates of free-space history.

</details>

<a name="privacy"></a>
## Privacy and updates

PC Hub processes your catalog locally. It does not send the catalog to a server or AI service. The public build stores preferences and marks in `%LOCALAPPDATA%\PC Hub Public\WebView`.

Version **1.9** can recheck pending uninstalls and the visible Startup list when you return. The optional 30-minute catalog refresh skips active searches, bulk selection, list reviews and open app cards. No background service is required after closing PC Hub.

Version checks request a checksum file from GitHub on demand or daily if enabled. To upgrade, back up your marks, close the app and extract the new build into a separate folder.

**Created by [Kirill · @feorey09](https://github.com/feorey09)** with AI assistance. When reporting an issue, include your Windows version and steps to reproduce it. Keep private paths, passwords and full catalogs out of reports.

---

<p align="center"><a href="https://github.com/feorey09/PC-Hub#readme">Русский</a> &nbsp; / &nbsp; <strong>English</strong> &nbsp; · &nbsp; <a href="./llms.txt">AI reference</a> &nbsp; · &nbsp; <a href="https://github.com/feorey09/PC-Hub/issues">Report an issue</a></p>
