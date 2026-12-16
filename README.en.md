<p align="center"><a href="README.md">Русский</a>　·　<b>English</b></p>

![Elden Ring Death Tracker by HOllOVED](assets/banner.png)

<p align="center"><strong>Track deaths, victories and time spent on each Elden Ring boss.</strong><br>
A desktop app for Windows that reads the game screen and keeps your stats on your PC.</p>

<p align="center">
  <a href="https://github.com/Kelteron/elden-ring-death-tracker/releases/download/v1.4.4/EldenRingDeathTracker-1.4.4-Windows-x64.zip"><img src="assets/download-en.svg" width="370" alt="Download for Windows x64 · v1.4.4"></a>
</p>

<p align="center">Windows 10 / 11 x64　·　No installer　·　English & Russian</p>

![Tracker showing six deaths and 6 minutes 31 seconds against Margit](assets/tracker-en.png)

*Sample playthrough in the English interface. The game footage is in Russian.*

## What’s new in 1.4.4

**Recognition works offline.** The app includes PaddleOCR PP-OCRv5 and ONNX Runtime and runs them on your CPU. There is no need to install Python, PowerShell or Windows OCR language packs.

- **Base game and Shadow of the Erdtree bosses.** The dictionary includes 180 English and Russian name pairs. When text runs together or part of a name is obscured, the tracker checks the dictionary and compares several frames if needed.
- **Deaths.** The tracker checks both the wording and the shape of the “YOU DIED” banner to reduce false alarms from visual effects and torchlight.
- **Fights.** Extra checks help filter out item notifications. When the bar briefly disappears, the tracker can resume the same attempt within 12 seconds. Victories require separate confirmation.

[Full changes since 1.3.35, test results and CPU usage](CHANGELOG.md#english)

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

1. Open **[Releases](https://github.com/Kelteron/elden-ring-death-tracker/releases)** on the repository page. Under **Assets** for **v1.4.4**, download `EldenRingDeathTracker-1.4.4-Windows-x64.zip` (49.3 MiB).
2. Choose **Extract All** and run `EldenRingDeathTracker.exe` from the extracted folder.
3. In Elden Ring, set **Screen Mode** to **Borderless Windowed** and return to the game. Tracking pauses when you switch to another window.

The ZIP contains the EXE, guides and licenses. GitHub’s automatic **Source code** archives do not include the app.

### Updating from a previous stable version

Close the tracker. To back up your progress, press **Win + R**, open `%LOCALAPPDATA%\EldenRingDeathTracker` and copy `data.json` to another folder. Run the new EXE under the same Windows account. Your profiles, settings and custom names load automatically. Experimental profiles stay separate.

## If an event is missed

1. Make sure the game is visible in the preview and its window has focus. If the preview is black, check that the game is set to **Borderless Windowed**.
2. Allow a few seconds for the tracker to read a name. If you die first, the death stays in the total and is assigned to the boss once the name is confirmed.
3. Keep the game visible until the victory message appears. Closing the game mid-fight can leave the recorded time incomplete.

### Local data

Open `%LOCALAPPDATA%\EldenRingDeathTracker` for profiles and settings (`data.json`), the event log (`journal.log`) and diagnostic screenshots (`shots`). Close the tracker on both PCs before transferring your data.

<a name="feedback"></a>

## Report a bug

Select **Report a bug** next to by HOllOVED or open [GitHub Issues](https://github.com/Kelteron/elden-ring-death-tracker/issues/new/choose). Opening the form from the app sends GitHub your tracker version, Windows version and build, primary display resolution and interface language. This requires internet access.

Add the game language, screen mode, boss name, event time and expected result. You attach screenshots and logs manually. Remove personal details and keep `data.json` private. Review the report before selecting **Create issue**.

An independent fan project by HOllOVED. Unaffiliated with FromSoftware and Bandai Namco.
