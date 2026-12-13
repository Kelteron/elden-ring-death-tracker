<p align="center"><a href="README.md">Русский</a>　·　<b>English</b></p>

![Elden Ring Death Tracker by HOllOVED](assets/banner.png)

<p align="center"><strong>Track deaths, victories and time spent on each Elden Ring boss.</strong><br>
A desktop app for Windows that reads the game screen and keeps your stats on your PC.</p>

<p align="center">
  <a href="https://github.com/Kelteron/elden-ring-death-tracker/releases/download/v1.3.35/EldenRingDeathTracker-1.3.35-Windows-x64.zip"><img src="assets/download-en.svg" width="370" alt="Download for Windows x64 · v1.3.35"></a>
</p>

<p align="center">Windows 10 / 11 x64　·　No installer　·　English & Russian</p>

![Tracker showing six deaths and 6 minutes 31 seconds against Margit](assets/tracker-en.png)

*Sample playthrough in the English interface. The game footage is in Russian.*

## Your playthrough at a glance

- **Boss history.** Bosses appear in the order you first encountered them. A check mark identifies victories. Deaths outside boss fights stay in the top row.
- **Custom names.** Right-click a boss and choose **Rename**. The tracker remembers the original name and adds future encounters to the same entry.
- **Separate profiles.** Use the **+** next to the profile selector to start a new journey without losing your previous stats.
- **Manual corrections.** Select a row and use **+1 death** or **−1 death** to correct a missed or duplicate count.

### In-game overlay

![Margit, the Fell Omen — 6 deaths](assets/overlay-en.png)

Turn on **Overlay** and **Preview**, then drag the counter within the preview to position it. The overlay shows the current boss and death count. Its background is shown here in solid grey for readability.

<a name="download"></a>

## Download and start

1. Open **[Releases](https://github.com/Kelteron/elden-ring-death-tracker/releases)** on the repository page. Under **Assets** for **v1.3.35**, download `EldenRingDeathTracker-1.3.35-Windows-x64.zip` (30.1 MiB).
2. Choose **Extract All** and run `EldenRingDeathTracker.exe` from the extracted folder.
3. In Elden Ring, set **Screen Mode** to **Borderless Windowed** and return to the game. Tracking pauses when you switch to another window.

The ZIP includes the app and both guides. GitHub’s **Source code** archives contain the repository files only.

## Troubleshooting

<details>
<summary>Why are names or wins missing?</summary>

The app uses Windows PowerShell and Windows OCR to read English or Russian text. Recognition can fail if OCR for the game's language is unavailable, the system blocks PowerShell or a message disappears too quickly. Check the preview and make sure the game window is active.

</details>

<details>
<summary>Where are my stats and screenshots?</summary>

Press **Win + R** and open `%LOCALAPPDATA%\EldenRingDeathTracker`. The app stores stats and settings in `data.json`, events in `journal.log` and diagnostic frames in `shots`. Close the tracker before copying your data to another PC.

</details>

<a name="feedback"></a>

## Report a problem

Open **[Issues → New issue](https://github.com/Kelteron/elden-ring-death-tracker/issues/new/choose)** and include the tracker version, game language, screen resolution, boss, time of the event, expected result and actual count. Check any log excerpts or screenshots for personal information before posting.

[What's new in 1.3.35](CHANGELOG.md#english) · Independent fan project by HOllOVED. Unaffiliated with FromSoftware or Bandai Namco.