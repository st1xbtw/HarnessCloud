<div align="center">

# 🎬 HarnessCloud Studio

**Автоматическая нарезка длинных видео и стримов в вертикальный формат 9:16**
*Shorts · Reels · TikTok — с караоке-субтитрами, баннерами, Telegram-ботом и автопостингом в Instagram Reels, TikTok, YouTube Shorts*

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-required-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-установка-windows)

[Telegram](https://t.me/em0heart) · [GitHub](https://github.com/st1xbtw/HarnessCloud) · [Releases](https://github.com/st1xbtw/HarnessCloud/releases)

</div>

---

> 🔒 **Работает локально и без API-ключей.** Распознавание речи (`faster-whisper`) и поиск лучших моментов (`E5-small ONNX`) выполняются на вашем ПК. Telegram-бот и автопостинг в Instagram Reels ([Zernio](#-автопостинг-в-instagram-reels-zernio)) опциональны.

---

## 📑 Содержание

- [⚡ Установка (Windows)](#-установка-windows)
- [✨ Возможности](#-возможности)
- [🚀 Первый запуск](#-первый-запуск)
- [🌐 Работа через VPN и прокси](#-работа-через-vpn-и-прокси)
- [⚙️ Настройка](#️-настройка)
- [🛠️ Диагностика и решение проблем](#️-диагностика-и-решение-проблем)
- [👩‍💻 Разработка из исходников](#-разработка-из-исходников)
- [📄 Лицензия](#-лицензия)
- [🔗 Ссылки](#-ссылки)

---

## ⚡ Установка (Windows)

### Вариант 1: готовый установщик (рекомендуется)

1. Скачайте последний **All-in-One** установщик `Setup.exe` со страницы [GitHub Releases](https://github.com/st1xbtw/HarnessCloud/releases).
2. Запустите его.

> ✅ Внутри уже есть собранное приложение, `ffmpeg` / `ffprobe`, `yt-dlp`, `deno` и модель **E5-small ONNX**.
> Python, Git и Node.js устанавливать **не нужно**.

### Вариант 2: установка из исходников через PowerShell

Откройте PowerShell и выполните одну строку:

```powershell
$u='https://raw.githubusercontent.com/st1xbtw/HarnessCloud/main/install.ps1'; $o="$env:TEMP\harnesscloud-install.ps1"; for($i=0;$i -lt 5;$i++){ try{ irm $u -OutFile $o -TimeoutSec 90; if((Get-Item $o).Length -gt 0){break} }catch{ Start-Sleep 2 } }; powershell -NoProfile -ExecutionPolicy Bypass -File $o
```

Скрипт делает до 5 попыток скачивания, потому что сеть и прокси иногда обрываются.
Если `raw.githubusercontent.com` недоступен, включите VPN или прокси и повторите.

**Установщик автоматически:**

- 🐍 ставит `uv` и Python 3.12;
- 📦 скачивает исходники и все библиотеки;
- 🎞️ загружает `ffmpeg` / `ffprobe` / `yt-dlp` / `deno` (с учётом системного прокси);
- 🖥️ создаёт команду `harnesscloud`, ярлык на рабочем столе и в меню «Пуск».

> Node.js и Git не нужны: собранный фронтенд уже лежит в репозитории.

### Команды после установки

Откройте **новое** окно терминала и используйте:

| Команда | Описание |
|---|---|
| `harnesscloud` | Запуск GUI (или ярлык «HarnessCloud Studio») |
| `harnesscloud update` | Быстрое обновление. Проекты и настройки **не затираются** |
| `harnesscloud doctor` | Диагностика: cv2, ffmpeg, yt-dlp, faster_whisper, сеть |
| `harnesscloud uninstall` | Удаление. Спросит, удалять ли проекты |

> 📂 **Код и данные разделены:**
> - программа: `%LOCALAPPDATA%\HarnessCloud\app`
> - проекты, настройки и баннеры: `%LOCALAPPDATA%\HarnessCloud\data`
>
> Поэтому `harnesscloud update` никогда не удаляет ваши данные.

---

## ✨ Возможности

| | Функция | Описание |
|:---:|---|---|
| 🎥 | **Сплит-экран с ИИ** | Отдельный блок для веб-камеры и экрана игры. Автопоиск рамки вебки, ручное выделение мышью, быстрые углы и пресеты стримеров |
| 🧠 | **Умный кроп** | Кроп по лицам (YuNet + слежение за говорящим), блюр-фон, центральный кроп, режим «фулл + залипалка» (`full_retention`) |
| 🎙️ | **Локальный ИИ** | Распознавание речи через `faster-whisper` (`auto` / `small` / `medium` / `large-v3-turbo`), семантический поиск и оценка виральности на базе E5-small |
| 💬 | **Караоке-субтитры** | Шрифт Montserrat ExtraBold, позиционирование в safe-zone |
| 🖼️ | **Баннеры с озвучкой** | PNG / GIF / WEBM / MP4, удаление зелёного и чёрного фона (chromakey), вставка в паузу речи с auto-ducking |
| 📺 | **Экономная нарезка VOD** | Для Twitch и YouTube сначала скачивается только звук для поиска моментов, видео — короткими фрагментами |
| 🤖 | **Telegram-бот** | Отправьте боту ссылку или выгрузите готовые клипы из Студии в чат |
| 📸 | **Автопостинг** | Публикация в Instagram Reels через Zernio: сразу или по расписанию |

---

## 🚀 Первый запуск

1. Запустите **HarnessCloud Studio** (или командой `harnesscloud`).
2. Вставьте ссылку на видео или стрим, либо выберите локальный файл.
3. Выберите:
   - 🧩 режим нарезки: умный ИИ-анализ (E5 + Whisper), локальный скоринг, по длительности, по громкости или по таймкодам;
   - 📐 формат кадра;
   - 💬 субтитры и баннер.
4. Нажмите **«Нарезать»**.
5. Готовые клипы появятся в сетке. Их можно открыть в редакторе, перерендерить, отправить в Telegram-бота или в Instagram Reels.

> 💡 Всё работает в локальном режиме без API-ключей. Выбранная модель Whisper скачивается один раз в локальный кэш. Модель E5-small ONNX уже встроена в установщик.

---

## 🌐 Работа через VPN и прокси

`ffmpeg`, `yt-dlp` и `huggingface_hub` не всегда читают системные настройки прокси Windows, поэтому HarnessCloud сам подбирает рабочий прокси в таком порядке:

1. 🔧 **Ручной адрес** `CUSTOM_PROXY`. Задаётся во вкладке ⚙️ *Настройки*, например `http://127.0.0.1:10809` или `socks5h://127.0.0.1:1080`.
2. 🪟 **Системный прокси Windows** (`ProxyEnable` / `ProxyServer`).
3. 🛡️ **Локальные порты VPN-клиентов** на `127.0.0.1`: `7890`, `10808`, `10809`, `2080`, `2081`, `1080`, `8080`.

> Если после включения или переключения VPN появились ошибки сети или зависли загрузки, нажмите кнопку **«Починить»** в Студии. Она сбросит зависшие процессы, перепроверит прокси, обновит правила рантайма и проверит доступ к YouTube.

---

## ⚙️ Настройка

Все настройки находятся во вкладке **⚙️ Настройки приложения** или в файле `.env` в папке данных.

<details>
<summary><b>💾 Вынос тяжёлых файлов на другой диск (HDD)</b></summary>

<br>

Укажите `STORAGE_ROOT` на диске со свободным местом. Порог проверки задаётся переменной `MIN_FREE_GB` (по умолчанию **3 ГБ**).

</details>

---

## 🛠️ Диагностика и решение проблем

Для начала запустите:

```bash
harnesscloud doctor
```

Команда проверяет `cv2.CascadeClassifier`, `ffmpeg`, `yt-dlp`, `faster_whisper` и сеть.

<details>
<summary><b>🎬 Видео не скачивается / SSL-ошибки YouTube</b></summary>

<br>

- Включите VPN.
- Проверьте `CUSTOM_PROXY` или системный прокси.
- Нажмите **«Починить»** в Студии.

</details>

<details>
<summary><b>🧠 Whisper не скачивается</b></summary>

<br>

Загрузчик по очереди пробует Hugging Face (через активный прокси или напрямую) и зеркало `hf-mirror.com`.

</details>

<details>
<summary><b>💽 Мало места на диске</b></summary>

<br>

Укажите `STORAGE_ROOT` на диске с достаточным объёмом свободного места.

</details>

<details>
<summary><b>🔍 Команда <code>harnesscloud</code> не найдена после обновления</b></summary>

<br>

Откройте **новое** окно терминала. PATH обновляется только для новых процессов.

</details>

---

## 👩‍💻 Разработка из исходников

```bash
git clone https://github.com/st1xbtw/HarnessCloud.git
cd HarnessCloud
uv sync                          # зависимости + dev-группа (pytest / ruff)
uv run python -m studio.desktop  # запуск GUI
```

### ✅ Проверки

```bash
uv run pytest -q                                              # все тесты
python -m unittest discover -s tests                          # офлайн-тесты (сетевые пропускаются)
uv run ruff check --select E9,F821,F823,F811,B023,F841 core studio bot utils
```

**Фронтенд:**

```powershell
cd studio/web
npm.cmd install
npx.cmd tsc --noEmit
npm.cmd run build   # sourcemap: false
```

> ⚠️ **Не используйте** `unittest discover -k "not real_ytdlp"`. Фильтр `-k` в unittest не поддерживает отрицание, поэтому команда запускает **0 тестов**. Для полного офлайн-прогона достаточно `python -m unittest discover -s tests`.

### 🌍 Сетевые тесты

Тесты против реального `yt-dlp.exe` и Twitch VOD по умолчанию пропускаются. Включаются явно:

```powershell
$env:HARNESSCLOUD_REAL_YTDLP = "1"
$env:HARNESSCLOUD_TEST_TWITCH_VOD_URLS = "https://www.twitch.tv/videos/<id1>,https://www.twitch.tv/videos/<id2>"
python -m unittest discover -s tests
```

> 📝 VOD на Twitch удаляются. Если все кандидаты недоступны, тест помечается как `skipped`, а не `FAILED`.
> Путь к `yt-dlp.exe` задаётся через `HARNESSCLOUD_YTDLP_EXE`. Если переменная не задана, используется `packaging/bin/yt-dlp.exe`, затем `yt-dlp` из `PATH`.

### 📦 Сборка фронтенда

Собранный `studio/web/dist/` хранится в репозитории, чтобы пользователям не нужен Node.js. После `npm run build` коммитьте изменения `dist/` **отдельным коммитом** `chore(dist): ...`, не смешивая их с правками исходников.

Аудит открытой публикации: `uv run python scripts/audit_public_export.py`

---

## 📄 Лицензия

Проект распространяется под **[GNU GPL v3.0](LICENSE)**.
Код открыт, но его нельзя закрыть и перепродавать.

---

## 🔗 Ссылки

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-@em0heart-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/em0heart)
[![GitHub](https://img.shields.io/badge/GitHub-st1xbtw%2FHarnessCloud-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/st1xbtw/HarnessCloud)

</div>

---

<div align="center">

⭐ Если проект оказался полезным, поставьте звезду на GitHub!

</div>
