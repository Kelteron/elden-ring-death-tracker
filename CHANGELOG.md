# Elden Ring Death Tracker · v1.4.4

**[Скачать для Windows x64 · Download for Windows x64](https://github.com/Kelteron/elden-ring-death-tracker/releases/download/v1.4.4/EldenRingDeathTracker-1.4.4-Windows-x64.zip)** · 49.3 MiB · [Русский](#ru) · [English](#english)

<a name="ru"></a>

## Русский

**1.4.4 — стабильное обновление для Windows 10 и 11 x64.** Трекер читает имена боссов и надписи о смерти и победе прямо на компьютере. Поддерживаются русский и английский языки основной игры и Shadow of the Erdtree.

### Как обновиться с 1.3.35

1. Закройте трекер. Для резервной копии нажмите **Win + R**, откройте `%LOCALAPPDATA%\EldenRingDeathTracker` и скопируйте `data.json` в другую папку.
2. Скачайте `EldenRingDeathTracker-1.4.4-Windows-x64.zip` из раздела **Assets**, распакуйте и запустите `EldenRingDeathTracker.exe`. В игре выберите режим **Оконный без рамки**.
3. Под той же учётной записью Windows трекер откроет прежние профили, настройки и статистику. Данные тестовых сборок из `EldenRingDeathTracker-Experimental` остаются отдельно.

### Что изменилось с 1.3.35

**Распознавание текста и имён**

- В EXE входят модель PaddleOCR PP-OCRv5 и ONNX Runtime для CPU. Больше не нужны PowerShell, языковые пакеты Windows OCR, Python и загрузка моделей при первом запуске. Для подсчёта событий интернет не нужен.
- Словарь содержит 180 уникальных пар русских и английских названий из 257 игровых идентификаторов. В него входят отдельные фазы, участники парных боёв и варианты противников. Повторяющиеся имена и фазы не равны числу отдельных боссов.
- Исправлены соответствия между локализациями. Например, «Птица смерти» соответствует Deathbird, а «Погребальная птица» — Death Rite Bird. Трекер узнаёт «ЛодочникТибия» без пробела и прежние варианты имени из сохранений.
- Точное совпадение можно принять сразу. При сомнениях трекер сравнивает до пяти чтений с разных кадров, выбирает большинство и повторяет попытку, если видит неоднозначный фрагмент. Для повторных встреч сохраняются дополнительные образцы подписи. Пользовательское имя остаётся на экране.

**Смерти и статистика**

- Сначала трекер ищет признаки экрана смерти на нескольких кадрах. Для подозрительных кадров он выделяет красные буквы, проверяет «ВЫ ПОГИБЛИ» или «YOU DIED» через OCR и сравнивает форму надписи с эталонами. При нечитаемом тексте остаётся резервная визуальная проверка.
- Уточнена фильтрация тёплого освещения на камне. На сохранённом кадре тёмного коридора, где раньше засчиталась ложная смерть, обновлённый детектор отклоняет событие.
- Пока имя нового босса не подтверждено, бой учитывается временно. Если игрок погиб до распознавания, смерть сохраняется в общем счётчике. При подтверждении имени она переходит к боссу без повторного начисления. Если имя так и не прочитано, смерть остаётся вне боя с боссом.

**Начало, пауза и окончание боя**

- Перед запуском OCR проверяются ширина полосы, положение подписи и красная заливка слева. Дополнительный фильтр отбрасывает подписи предметов вроде «Амулет со свя…». Это снижает риск регистрации уведомления как боя.
- При кратком исчезновении полосы у известного босса с запасом здоровья выше 12% трекер может продолжить попытку в течение 12 секунд. Для этого должны совпасть босс и уровень здоровья с допуском в 5 процентных пунктов. После перехода в ожидание таймер не прибавляет паузу. Смерть или победа отменяет продолжение.
- При низком здоровье по-прежнему важна надпись о победе. Исчезновение полосы само по себе её не подтверждает. Если принудительно закрыть игру в бою, трекер может не зафиксировать окончание попытки и её полную длительность.

**Нагрузка и диагностика**

- Трекер сначала проверяет уже известное положение полосы. Если эта проверка не проходит, он снова ищет её по всей нижней области экрана. Поиск надписи о победе выполняется только в подходящий момент. Частоту анализа не снижали.
- В журнале появились оценки OCR и сходства с эталоном, идентификаторы попыток распознавания и причины отклонения неподтверждённых боёв.
- Нажмите **Сообщить об ошибке** рядом с by HOllOVED. При открытии формы GitHub получает версию приложения, версию и сборку Windows, разрешение основного экрана и язык интерфейса. Журнал и кадры прикладываются вручную. Публикацию подтверждаете вы.

### Проверка перед выпуском

Прошли 312 автоматических тестов. При повторной обработке 44 архивных кадров результаты сравнения 1.4.3 и 1.4.4 совпали, включая 19 кадров с именами, четыре настоящие смерти и одну ложную. На одном ПК в двух разных игровых сессиях средняя загрузка CPU вне боя после запуска OCR составила 2,55% у 1.4.3 и 2,26% у 1.4.4. Для каждой версии взяли 217 двухсекундных интервалов. Результат зависит от ПК и сцены.

---

## English

**1.4.4 is a stable update for Windows 10 and 11 x64.** The tracker reads boss names, death banners and victory messages on your PC. It supports English and Russian in the base game and Shadow of the Erdtree.

### Updating from 1.3.35

1. Close the tracker. To back up your progress, press **Win + R**, open `%LOCALAPPDATA%\EldenRingDeathTracker` and copy `data.json` to another folder.
2. Download `EldenRingDeathTracker-1.4.4-Windows-x64.zip` from **Assets**, extract it and run `EldenRingDeathTracker.exe`. Set Elden Ring to **Borderless Windowed**.
3. Run the app under the same Windows account to reuse your stable profiles, settings and statistics. Test profiles in `EldenRingDeathTracker-Experimental` stay separate.

### Changes since 1.3.35

**Text recognition and boss names**

- The EXE bundles PaddleOCR PP-OCRv5 and ONNX Runtime for CPU inference. You no longer need PowerShell, Windows OCR language packs, Python or a first-run model download. Tracking works offline.
- The dictionary maps 257 in-game text IDs to 180 distinct Russian and English name pairs. It covers individual phases, opponents in group fights and enemy variants. These counts include repeated names and phases, so they do not represent unique bosses.
- Corrected localization mappings distinguish Deathbird («Птица смерти») from Death Rite Bird («Погребальная птица»). The tracker recognizes joined words such as `TibiaMariner` and older spellings in saved profiles.
- An exact match can be accepted immediately. For uncertain readings, the tracker compares up to five frames, looks for a majority and retries ambiguous fragments. It remembers additional samples of the name on the health bar for future encounters. Your custom display name stays in place.

**Deaths and statistics**

- The tracker first looks for signs of a death screen across multiple frames. On candidate frames it isolates red lettering, checks for “YOU DIED” or “ВЫ ПОГИБЛИ” with OCR and compares the letter shapes with reference patterns. A visual fallback remains available when the text is hard to read.
- Improved filtering of warm light on stone prevents a previously recorded false death in a dark corridor.
- A new encounter stays provisional until the tracker confirms the name. If you die before that happens, the total still increases. Confirming the name assigns that death to the boss without counting it twice. If the name remains unreadable, the death stays outside boss fights.

**Starting, pausing and ending fights**

- Before running OCR, the tracker checks bar width, label position and red fill near the left edge. A second filter rejects item text such as “Amulet” and “Talisman”. This reduces false encounters caused by item notifications.
- If a known boss’s bar disappears above 12% HP, the tracker can resume the attempt within 12 seconds. The boss must match and the health reading must be within five percentage points of the previous value. The timer excludes the pause once the fight enters the waiting state. A death or victory prevents resumption.
- At low HP, the tracker still looks for a victory message. A disappearing bar alone does not confirm a win. Forcing the game to close during a fight can leave the end of the attempt and its full duration unrecorded.

**Performance and diagnostics**

- The tracker checks the last known bar position first. If that check fails, it searches the full lower HUD area again. It scans for victory messages only when a win is possible. The sampling rate stays the same.
- The event log now includes OCR confidence, banner similarity, recognition IDs and details about discarded encounters.
- Select **Report a bug** next to by HOllOVED. Opening the form sends GitHub your tracker version, Windows version and build, primary display resolution and interface language. You choose whether to attach screenshots or logs and when to publish the issue.

### Release checks

All 312 automated tests passed. Versions 1.4.3 and 1.4.4 produced matching results on 44 archived frames, including 19 boss-name frames, four actual deaths and one false alarm. In two separate play sessions on one PC, the tracker averaged 2.55% CPU in 1.4.3 and 2.26% in 1.4.4 outside boss fights after OCR warmed up. Each sample covered 217 two-second intervals. Results vary by hardware and scene.

---

**SHA-256** · `EldenRingDeathTracker-1.4.4-Windows-x64.zip`

```text
d295867c1acfc7cf0feceb10db6a82a1d8442f9d40a3d4fa354807b23d37590a
```

---

# Elden Ring Death Tracker · v1.3.35

<a name="ru-135"></a>

## Русский

- Трекер точнее оценивает здоровье босса, когда узор у края полосы перекрывает часть заливки.
- Если рамка пропала, трекер ищет нижнюю кромку и красную заливку на месте ранее обнаруженной полосы.
- При доступном OCR трекер ждёт надпись о победе. Исчезновение полосы при низком здоровье больше не даёт победу само по себе.
- При повторном появлении почти пустой полосы того же босса таймер может продолжить текущую попытку.

Проверено на сохранённых кадрах и в автоматических тестах. Для проверки в игре особенно полезны сообщения о пропущенных победах и расхождениях времени боя.

<a name="english-135"></a>

## English

- Boss health readings are more accurate when the ornament at the edge obscures part of the red fill.
- If the frame disappears, the tracker looks for a lower border and red fill at the previous bar position.
- With OCR available, the tracker waits for the victory message. Losing sight of a low-health bar alone no longer triggers a win.
- When the same boss's nearly empty health bar returns, the timer can resume the current attempt.

Tested on recorded frames and in automated tests. Reports of missed victories and inaccurate fight times during live play are especially useful.