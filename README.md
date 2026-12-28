🎵 Music Remote — Wi-Fi PC & Media Controller




🇷🇺 Русский | 🇬🇧 English

🇷🇺 Описание

Music Remote — это быстрое и безопасное приложение для полного управления музыкой и компьютером на Windows со смартфона Android по локальной Wi-Fi сети. Работает напрямую через домашний роутер без облачных серверов, регистраций и задержек.

✨ Основные возможности

• 🎵 Управление любым плеером и браузером: Play / Pause, следующий и предыдущий трек, перемотка пальцем по полосе прогресса, живая обложка альбома и название трека в реальном времени (Яндекс Музыка, Spotify, YouTube, VK, Chrome, AIMP и др. через Windows SMTC).
• 🎚️ Микшер громкости по приложениям: отдельная регулировка громкости и Mute для каждой запущенной программы (браузер, игры, Discord, Telegram) + общая громкость системы.
• 🖱️ Беспроводной тачпад и клавиатура: управление курсором (60 FPS), левый/правый клик, скролл двумя пальцами и ввод текста (включая кириллицу) с клавиатуры телефона.
• 🖥️ Полный контроль системы:
	• Включение / отключение веб-камеры и микрофона ПК в один тап.
	• Мгновенный скриншот экрана ПК прямо на телефон.
	• Двусторонний обмен буфером обмена (Телефон ↔ ПК).
	• Управление питанием (блокировка экрана, сон, перезагрузка, выключение с таймером отмены).
• 🔒 Защита от посторонних в сети: привязка конкретного телефона по 16-символьному криптостойкому токену через сканирование QR-кода с экрана ПК. Все неавторизованные запросы отклоняются (403 Forbidden).
• 🪟 Удобное окно и системный трей Windows: никаких чёрных окон консоли — компактный тёмный интерфейс с QR-кодом, статусом подключения, автозапуском с Windows и сворачиванием в трей.

📸 Скриншоты

💡 Перетащите сюда скриншоты окна ПК и экрана телефона перед сохранением.

🚀 Быстрый старт (без установки дополнительных программ)

1. Перейди в раздел Releases (Скачать последнюю версию) и скачай два файла:
	• MusicRemoteServer.exe — для Windows
	• MusicRemoteClient.apk — для Android
2. На компьютере: запусти MusicRemoteServer.exe (при запросе Брандмауэра Windows разреши доступ для частных сетей, порт 8765).
3. На телефоне: установи MusicRemoteClient.apk, открой приложение, нажми «Сканировать QR-код» и наведи камеру на окно программы на мониторе.
4. Готово! Телефон запомнит ключ и при следующих запусках будет подключаться автоматически.

🇬🇧 English Overview

Music Remote is a lightweight, zero-cloud remote controller for Windows PCs built with Rust (tokio, axum, egui, Windows SMTC & Core Audio APIs) and native Android (Kotlin, Jetpack Compose, OkHttp, CameraX).

Features

• Universal Media Control: Play/Pause, Next/Prev, interactive seek slider, and real-time album art & track metadata via Windows SMTC.
• Per-App Volume Mixer: Control volume and mute individual apps (Chrome, Discord, Games, Spotify) independently.
• Touchpad & Keyboard: Smooth 60 FPS cursor movement, two-finger scrolling, LMB/RMB clicks, and Unicode keyboard input.
• System Controls: Toggle PC webcam & microphone, capture on-demand screen previews, sync clipboard, and manage power states (Lock, Sleep, Restart, Shutdown).
• QR-Code Token Security: Strict local Wi-Fi pairing via a 16-character secret token (403 Forbidden for unauthorized devices).

Download

Grab the ready-to-use MusicRemoteServer.exe and MusicRemoteClient.apk from the Releases page.
