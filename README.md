# Choco Hub

**Звук, цвет, голос и видео — в одном окне.**

Choco Hub — лаунчер и набор из четырёх локальных приложений для Windows 10/11 x64:

- **Choco Sound** — профили, эквалайзер, эффекты и выбор приложений (через VB-CABLE);
- **Choco Vision** — цвет монитора: яркость, контраст, гамма, насыщенность, оттенок, профили и «Оригинал»;
- **ChocoMorph** — обработка голоса для микрофона: профили, эффекты, шумодав;
- **Choco Studio** — локальная видео-мастерская: motion blur (RIFE), грейд, 4K, NVENC.

Всё считается локально: звук, дисплей, микрофон и видео не уходят в облако.

## Скачать

- **Установщик:** [ChocoHub-Setup.exe](https://github.com/prostozeylip-create/ChocoHub/releases/latest/download/ChocoHub-Setup.exe)
- **Промо-ролик (40 c, 1080p60):** [ChocoHub-Promo-40s.mp4](https://github.com/prostozeylip-create/ChocoHub/releases/latest/download/ChocoHub-Promo-40s.mp4)
- Все релизы: [Releases](https://github.com/prostozeylip-create/ChocoHub/releases)

## Установка

1. Скачай `ChocoHub-Setup.exe` в `Downloads`.
2. **Не запускай установщик из папки OneDrive** — Windows/Inno в этом случае может выдать ошибку `is-….tmp / Ошибка 5`. Запускай из `Downloads` или другой локальной папки.
3. Запусти установщик (права администратора для самого Hub не нужны; VB-CABLE — отдельная галочка, драйвер попросит UAC).
4. Ярлык **Choco Hub** появится в меню Пуск.

Настройки хранятся в `%LOCALAPPDATA%` (ChocoHub, ChocoSound, ChocoVision, ChocoStudio) и не удаляются при обновлении.

## Обновления

Hub при запуске проверяет [последний релиз](https://github.com/prostozeylip-create/ChocoHub/releases/latest). Если версия новее — внизу слева появляется кнопка **«Обновить»**: скачивает установщик, проверяет размер/SHA256 и перезапускает Hub. Своего сервера не нужно — используется GitHub Releases. Проверить вручную можно кликом по номеру версии.

## Важно

- Установщик **не подписан**: SmartScreen может показать «Неизвестный издатель» → «Подробнее» → «Выполнить в любом случае».
- Choco Studio использует `f0e/blur` (GPL-3.0), FFmpeg, VapourSynth, RIFE-ncnn-Vulkan; права принадлежат их авторам.
- Требуется Windows 10/11 x64, WebView2 (входит в Windows 11; для Windows 10 — Microsoft Edge WebView2 Runtime).
- Для Vision нужен NVIDIA (NVAPI) или AMD (ADL); для Studio motion blur — Vulkan-совместимая видеокарта.
