# RobotFace — робот с живым лицом, офлайн-чатботом и веб-пультом

Проект интерактивного робота с процедурно генерируемым «живым» лицом на базе **ESP32-S3 N16R8**, веб-интерфейсом для управления, потоковой базой знаний на `microSD` и профилями масштабирования/цветности экранов. Связка из двух `ESP8266` и `Arduino Mega` заменена единым микроконтроллером с 16 МБ Flash и 8 МБ OPI PSRAM [span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).

## 📸 Что это?

Робот умеет:
* Отображать **49 встроенных эмоций** (плюс пользовательские слоты из `LittleFS` / `SD` / `WebUI`), одноразовые анимации, моргание, субтитры и анимацию «Слушаю → Говорю» на спрайте `240×320`
* Принимать команды через Wi-Fi (`WiFiMulti` + fallback в точку доступа `RobotFace`, mDNS `http://robotface.local` или IP по Serial)
* Общаться через чат: потоковый поиск по `/data/kb.tsv` на `microSD` (Core 0, блоки по 2 КБ под SPI-мьютексом) или локальные/облачные LLM (`Ollama` / `OpenAI`-совместимые API), а также озвучивать ответы в веб-панели через `Silero TTS` с fallback на `speechSynthesis`
* Управлять моторами через драйвер `DRV8833` и сервоприводами наклона груди (`MG996R`, нативный LEDC 50 Гц) напрямую с ESP32-S3
* Адаптировать вывод под разные разрешения и режимы цветности (включая монохромные профили, дизеринг/инверсию и предпросмотр)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)

## 🧩 Архитектура

Вместо трёх узлов (`ESP8266` Main + `ESP8266` Face + `Arduino Mega`) используется **единый узел на ESP32-S3 N16R8 (16 MB Flash, 8 MB OPI PSRAM)**:
* **Core 1 / основной цикл:** рендер лица через `EmotionLib` в PSRAM-спрайты `TFT_eSprite` (`spr` и `outSpr`), опрос тачскрина `XPT2046`, обработка `WebServer` и `mDNS`, управление `DRV8833` и `LEDC`
* **Core 0 / фоновые задачи:** потоковое чтение `/data/kb.tsv` с `microSD` под мьютексом `g_sd.lockSpi()`, чтобы не мешать отрисовке дисплея
* **Хранилище:** настройки `/settings.json` в `LittleFS`; база знаний `/data/kb.tsv`, `/data/sound_map.json`, `/sounds/` и `/melodies/` на `microSD` (FAT32)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)

## 📂 Структура кода (Основные модули)

* **`platformio.ini`:** конфигурация `esp32-s3-devkitc-1` (`pioarduino`, `qio_opi`, `TFT_eSPI`, `ArduinoJson`, pre-скрипт `scripts/sync_emotions.py`)
* **`src/main.cpp`:** инициализация, `setup()`/`loop()`, тачскрин, OSD, субтитры, моторы `DRV8833`, сервы `LEDC`, `applyDisplayConfig()`
* **`src/config.h`:** пины ESP32-S3, структура `Settings` (включая `disp_*`, `stt_*`, `tts_*`, Wi-Fi)
* **`src/webui.cpp`:** HTML/CSS/JS веб-пульт, API управления, чат, настройки, статус и работа с `microSD`
* **`src/face.cpp` и `lib/EmotionLib/`:** фасад `RobotFace` поверх `EmotionLib` (`eye_renderer.cpp`, `effect_renderer.cpp`, `emotion_player.cpp`, `emotions_map.h`)
* **`src/emotions_db.cpp` и `src/custom_emotions.cpp`:** единый доступ к встроенным и пользовательским эмоциям
* **`src/display_profiles.cpp`:** профили дисплеев и режимов цветности (`full_color`, монохромные режимы, `mono_gray4`, `mono_eink`)
* **`src/sd_manager.cpp`:** монтирование `SD`, SPI-мьютекс, потоковый поиск по `/data/kb.tsv`
* **`src/brain.cpp`:** асинхронный запрос к локальной БЗ или LLM
* **`src/ru_font.h`:** растровый UTF-8 шрифт с кириллицей и переносом строк для субтитров[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)

## 🛠 Схема соединения

Оба экрана (`ILI9341 240×320` и второй тестовый/исходный `ST7735S 80×160`), тачскрин `XPT2046` и `microSD` подключены к `ESP32-S3` через общую SPI-шину на макетной плате (питание `3V3`, `GND`, `MOSI` и `SCLK` разветвляются через ряды макетной платы, у каждого дисплея свой `CS`[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)).

### Основной дисплей ILI9341 240×320 + тачскрин XPT2046 + microSD (общая SPI-шина)

* **GPIO 11** ---> `MOSI` / `T_DIN` / `SD_CMD`
* **GPIO 12** ---> `SCLK` / `T_CLK` / `SD_CLK`
* **GPIO 21** <--- `MISO` / `T_DO` / `SD_DAT0`
* **GPIO 10** ---> `TFT_CS` (основной экран `ILI9341`)
* **GPIO 9**  ---> `TFT_DC` (основной экран `ILI9341`)
* **GPIO 14** ---> `TFT_RST` (основной экран `ILI9341`)
* **GPIO 38** ---> `TOUCH_CS` (`XPT2046`)
* **GPIO 39** ---> `TOUCH_IRQ` (вход с подтяжкой)
* **GPIO 40** ---> `SD_CS` (`microSD`)
* **GPIO 48** ---> встроенный RGB LED статуса
* **Питание дисплея/логики:** `3V3` (подсветка в коде закомментирована на `GPIO 13`, при необходимости подключается отдельно)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)

### Второй дисплей ST7735S 80×160 (на макетке, параллельно по SPI)

* **GPIO 11** ---> `SDA` / `MOSI` (общий ряд на макетке с `ILI9341`)
* **GPIO 12** ---> `SCL` / `SCLK` (общий ряд на макетке с `ILI9341`)
* **GPIO 1**  ---> `CS` (выделенный чип-селект второго экрана)
* **GPIO 2**  ---> `DC` / `RS`
* **GPIO 42** ---> `RES` / `RST`
* **3V3**     ---> `VCC` и `BLK` / `BL` (общий ряд питания на макетке)
* **GND**     ---> `GND` (общая земля на макетке)

### Драйвер моторов DRV8833 (ESP32-S3)

* **GPIO 6**  ---> `AIN1`
* **GPIO 7**  ---> `AIN2`
* **GPIO 15** ---> `BIN1`
* **GPIO 16** ---> `BIN2`
* **GPIO 17** ---> `STBY` (подтянут в `HIGH`)[span_27](start_span)[span_27](end_span)[span_28](start_span)[span_28](end_span)

### Сервоприводы MG996R (наклон груди, LEDC 50 Гц)

* **GPIO 4** ---> `PIN_SERVO_L` (левый)
* **GPIO 5** ---> `PIN_SERVO_R` (правый)
* **Питание и GND:** отдельный силовой DC-DC с общей землёй с ESP32-S3[span_29](start_span)[span_29](end_span)[span_30](start_span)[span_30](end_span)

## 🎭 Библиотека эмоций и код отрисовки

Встроенные эмоции описаны в `lib/EmotionLib/include/emotions_map.h`, а доступ к ним и к пользовательским слотам идёт через `emotions_db.cpp` и `face.cpp` (`RobotFace::setEmotion()`). Отрисовка каждого глаза выполняется в `lib/EmotionLib/src/eye_renderer.cpp` (`emoRenderEye`) с учётом `monoMode` и спец-шаблонов (`EX_EYE_SPIRAL`, `EX_EYE_X`, `EX_EYE_HEART` и др.).

### Список встроенных эмоций (49 шт.)

`neutral`, `happy`, `sad`, `angry`, `surprised`, `sleepy`, `thinking`, `love`, `fear`, `shy`, `wink`, `cool`, `dizzy`, `dead`, `suspicious`, `excited`, `heroic`, `victorious`, `crying`, `breakup`, `laughing`, `mischievous`, `playful`, `proud`, `bored`, `confused`, `curious`, `guilty`, `shocked`, `nervous`, `jealous`, `grateful`, `meditating`, `dreaming`, `nostalgic`, `system_error`, `loading`, `low_battery`, `hungry`, `eating`, `thirsty`, `drinking`, `cold`, `hot`, `sick`, `sneezing`, `singing`, `dancing`, `idea`[span_31](start_span)[span_31](end_span)[span_32](start_span)[span_32](end_span)

### Пример кода отрисовки (из `src/face.cpp` и `lib/EmotionLib/src/eye_renderer.cpp`)

```cpp
void RobotFace::setEmotion(int idx, bool instant) {
  int total = emotionTotalCount();
  if (idx < 0 || idx >= total) idx = 0;
  _emo = idx;
  _manualTriplet = false;

  int base = emoBuiltinCount();
  if (idx < base) {
    const EmotionRecord* rec = emoMapAt(idx);
    if (rec) {
      EmotionPlayer::playAnims(rec->anims, instant);
      return;
    }
  }
  EmotionPlayer::playAnims(0, 0, 0, instant);
}

void emoRenderEye(TFT_eSprite &s, const EyeRenderParams &p) {
  int32_t hw = (BASE_EYE_HALF_W * p.sxQ8) >> 8;
  int32_t hh = (BASE_EYE_HALF_H * p.syQ8) >> 8;
  if (hw < 6) hw = 6;
  if (hh < 6) hh = 6;

  const uint16_t col   = p.color;
  const uint16_t glow1 = p.monoMode ? 0x0000 : emoMix565(0x0000, col, 58);
  // далее спец-шаблоны (спираль, крестик, сердце), капсула Q4 и блики
}
```

## Схема проекта на WOKWI

https://wokwi.com/projects/480497201481407489

## 🧾 Смета и комплектующие

Полная смета ведётся в таблице: Смета

В таблице хранятся сразу два списка:

* **Идеальный вариант** — колонка «Позиция»: что лучше всего купить для сборки этого робота.
* **Наш вариант** — колонка «Наш вариант»: что купили на самом деле, если взяли другой товар. Пусто — значит, купили ровно то, что в идеальном списке.

Колонка **«Статус»**: `Заказано` / `Есть` (было с самого начала) / `Не заказано` / `Не нужно`.
Колонка **«Приоритет»**: `Нужно` / `Желательно` / `Если понадобится` / `Есть`.
Все позиции с приоритетом «Нужно» уже заказаны

### ✅ Было с самого начала

| Компонент | Кол-во | Для чего |
|---|---|---|
| Arduino Mega 2560 | 1 | Сейчас крутит моторы ног; после перехода на ESP32-S3 — запасная |
| ESP8266 NodeMCU | 2 | Плата А (Main: Wi-Fi, мозг) и плата Б (Face: экран, связь с Mega) |
| TFT IPS ST7735S 0.96" 80×160, SPI | 1 | Текущий экран лица |
| Модуль microSD (SPI) | 1 | Звуки и голос (TTS) с карты |
| Драйвер моторов DRV8833 | 1 | Моторы ног |
| Сервоприводы MG996R | 4 | Бёдра и колени |
| ИК-датчик препятствий E18-D50NK | 1 | «Бампер»: есть препятствие / нет, 3–80 см |
| Гироскоп-акселерометр MPU6050 | 1 | Наклон и падение |
| Провод 26AWG, набор JST/Dupont, термоусадка | — | Монтаж |
| Провода Дюпон, резисторы 10 кОм и 1 кОм | — | Макетирование, делители |
| «Крона» 9 В для Arduino Mega | 1 | Только для тестов |
| Мультиметр DT-830B + «Крона» 9 В | 1 | Прозвонка и замеры |

### 📦 Заказано

| Компонент | Кол-во | Для чего |
|---|---|---|
| ESP32-S3 N16R8 | 1 | Новый единый мозг |
| Драйвер серво PCA9685 (16 каналов, I2C) | 1 | Все 8 серво по двум проводам |
| Микрофон INMP441 (I2S) | 1 | Голосовые команды |
| Усилитель MAX98357A (I2S) | 1 | Динамик |
| Дальномер VL53L1X | 1 | Расстояние до предметов до 4 м |
| Сервоприводы MG90S | 4 | Руки: по 2 на руку |
| Li-ion 14500 + 2 платы BMS 2S | 4 + 2 | Питание моторов ног (в отсеках ног) |
| Li-ion 18650 + BMS 2S 15–20 А + держатель | 2 + 1 + 1 | Питание серво и электроники (на спине) |
| Модули зарядки 2S Type-C | 3 | По одному на каждую сборку |
| DC-DC 6 В ≥8 А и DC-DC 5 В 3 А | 1 + 1 | Шина серво и шина электроники |
| Конденсаторы 1000 мкФ | 10 | Против просадок и перезагрузок |
| Силиконовый провод 18AWG | 1 м | Силовая проводка |

### 🛒 Следующие покупки

| Компонент | Идеальный вариант | Наш вариант |
|---|---|---|
| Круглый экран | GC9A01 1.28" 240×240 | GC9D01 0.71" 160×160 |
| Плата с камерой | ESP32-S3 CAM (OV2640/OV3660) | — |
| Широкоугольный объектив | OV2640 120–160° | — |

### ⚡ Схема питания

* **Ноги:** 2× Li-ion 14500 в каждом отсеке = 2S (7.4 В) со своей BMS → только моторы ног.
* **Спина:** 2× 18650 (2S, 7.4 В) → DC-DC 6 В на все серво и DC-DC 5 В на электронику.
* Земли всех источников соединены. 

## 🚀 Планы на будущее

* **Аппаратная замена:** переход с ESP8266 и Arduino Mega на **ESP32-S3** (с PSRAM). Одна плата заменит платы А, Б и Mega: веб-сервер, спрайты лица, Wi-Fi, моторы, серво и датчики.
* **Новое лицо:** круглый экран вместо ST7735 80×160 (выбран GC9D01 0.71" 160×160).
* **Руки:** 4 сервопривода MG90S, по 2 на руку.
* **Аудио:** микрофон INMP441 и усилитель MAX98357A, звуки и TTS с SD-карты, голосовые команды.
* **Зрение:** плата камеры на ESP32-S3. Видео идёт на пульт по Wi-Fi напрямую с камеры, а результаты распознавания (лицо, препятствие) — в мозг по ESP-NOW.
* **Датчики:** дальномер VL53L1X спереди, ИК-датчик E18-D50NK как бампер, гироскоп MPU6050 для равновесия.
* **Автономное питание:** Li-ion сборки 2S в ногах и на спине с зарядкой по Type-C

### Позже, если понадобится

* Моторы **N20** — если родным моторам ног не хватит мощности.
* DC-DC 6 В для моторов ног — если ограничения ШИМ в коде не хватит.
* Отдельный динамик — если штатный окажется слабым.
* Удлинители серво, металлические качалки для MG996R, макетные платы, гребёнки, керамические конденсаторы.
