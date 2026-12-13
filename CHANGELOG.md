# Elden Ring Death Tracker · v1.3.35

<a name="ru"></a>

## Русский

- Трекер точнее оценивает здоровье босса, когда узор у края полосы перекрывает часть заливки.
- Если рамка пропала, трекер ищет нижнюю кромку и красную заливку на месте ранее обнаруженной полосы.
- При доступном OCR трекер ждёт надпись о победе. Исчезновение полосы при низком здоровье больше не даёт победу само по себе.
- При повторном появлении почти пустой полосы того же босса таймер может продолжить текущую попытку.

Проверено на сохранённых кадрах и в автоматических тестах. Для проверки в игре особенно полезны сообщения о пропущенных победах и расхождениях времени боя.

<a name="english"></a>

## English

- Boss health readings are more accurate when the ornament at the edge obscures part of the red fill.
- If the frame disappears, the tracker looks for a lower border and red fill at the previous bar position.
- With OCR available, the tracker waits for the victory message. Losing sight of a low-health bar alone no longer triggers a win.
- When the same boss's nearly empty health bar returns, the timer can resume the current attempt.

Tested on recorded frames and in automated tests. Reports of missed victories and inaccurate fight times during live play are especially useful.