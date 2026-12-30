================================================================================
X-AIR KEYMIDI PRO (DEMO v1.0) — ІНСТРУКЦІЯ ЗІ ВСТАНОВЛЕННЯ ТА ЗАПУСКУ
================================================================================

1. РОЗПАКУВАННЯ АРХІВУ
   • Обов'язково повністю розпакуйте весь вміст архіву в окрему папку 
     (наприклад, на Робочий стіл або на диск D:\X-Air_KeyMidi).
   • НЕ запускайте програму безпосередньо з вікна архіватора (WinRAR / 7-Zip) — 
     у папці поруч зі скриптом мають знаходитися папка "Lib", файл 
     "AutoHotInterception.dll" та файли налаштувань (.ini).

2. ВСТАНОВЛЕННЯ РУШІЯ AUTOHOTKEY v2 (ВИКОНУЄТЬСЯ ЛИШЕ ОДИН РАЗ)
   • Якщо на вашому ПК ще не встановлено AutoHotkey v2.0+, запустіть інсталятор 
     AutoHotkey v2 із цієї папки та натисніть "Install".
   • Після встановлення закрийте вікно привітання AutoHotkey.

3. ЗАПУСК КОНСОЛІ X-AIR KEYMIDI
   • Двічі клікніть по головному файлу скрипта (X-Air_KeyMidi_DEMO v 1.0.ahk).
   • При запиті контролю облікових записів Windows (UAC) натисніть "Так" (Yes) — 
     права адміністратора потрібні для перехоплення клавіатури та роботи MIDI.

4. ПІДКЛЮЧЕННЯ ДО МІКШЕРА BEHRINGER X AIR (XR12 / XR16 / XR18)
   • Переконайтеся, що ваш ПК підключений до тієї ж Wi-Fi / LAN мережі, що й пульт.
   • У вікні консолі натисніть лівою кнопкою миші на індикатор статусу 
     ("No Connect" або IP-адресу) та виберіть IP вашого мікшера 
     (наприклад: 192.168.1.1 для прямого Wi-Fi пульта або IP роутера).
   • Коли зв'язок встановиться, індикатор засвітиться зеленим, а канали 
     автоматично підтягнуть свої назви та кольори з мікшера.

5. ПІДКЛЮЧЕННЯ MIDI-КОНТРОЛЕРА (KORG nanoKONTROL ТА ІНШІ)
   • Підключіть MIDI-контролер до USB до або після запуску програми.
   • Натисніть кнопку "UPD" на панелі, щоб оновити список MIDI-пристроїв.
   • Натисніть "?" на верхній панелі консолі, щоб відкрити повну довідку 
     щодо гарячих клавіш, плавного підхоплення (Soft Takeover) та режиму LEARN.

--------------------------------------------------------------------------------
ПРИМІТКА ДЛЯ ДЕМО-ВЕРСІЇ:
• Тривалість безперервної роботи демо-сесії обмежена таймером у заголовку вікна, 
  після чого передбачена пауза перед наступним запуском.
• Під час введення тексту в інших програмах перемикайте режим клавіатури на 
  "TXT" (кнопка на панелі або клавіша F6 / ScrollLock).


================================================================================
X-AIR KEYMIDI PRO (DEMO v1.0) — INSTALLATION & QUICK START GUIDE
================================================================================

1. EXTRACT THE ARCHIVE
   • Extract the entire archive into a separate folder on your PC 
     (for example, on your Desktop or D:\X-Air_KeyMidi).
   • DO NOT run the script directly from inside WinRAR / 7-Zip. The "Lib" folder, 
     "AutoHotInterception.dll", and configuration files (.ini) must remain in 
     the same directory next to the script.

2. INSTALL AUTOHOTKEY v2 ENGINE (ONE-TIME SETUP)
   • If AutoHotkey v2.0+ is not yet installed on your computer, run the 
     AutoHotkey v2 installer included in this folder and click "Install".
   • Once installation finishes, close the AutoHotkey welcome window.

3. LAUNCH X-AIR KEYMIDI CONSOLE
   • Double-click the main script file (X-Air_KeyMidi_DEMO v 1.0.ahk).
   • Click "Yes" when prompted by Windows User Account Control (UAC). 
     Administrator privileges are required for keyboard interception and MIDI I/O.

4. CONNECT TO BEHRINGER X AIR MIXER (XR12 / XR16 / XR18)
   • Make sure your PC is connected to the same Wi-Fi or LAN network as the mixer.
   • Left-click the connection status box ("No Connect" or IP address) on the 
     console and select or enter your mixer's IP address 
     (e.g., 192.168.1.1 for mixer Access Point, or your router's assigned IP).
   • Once connected, the status turns green and channel names/colors will sync 
     automatically from the mixer.

5. CONNECT MIDI CONTROLLER (KORG nanoKONTROL & OTHERS)
   • Plug in your USB MIDI controller before or after starting the console.
   • Click the "UPD" button on the console to scan and connect your MIDI device.
   • Click the "?" button on the top bar to open the full user manual covering 
     hotkeys, Soft Takeover, and MIDI/Keyboard LEARN modes.

--------------------------------------------------------------------------------
DEMO VERSION NOTES:
• Each demo session runs for a limited time displayed in the window title bar, 
  followed by a short cooldown period before the next launch.
• When typing text in other apps, switch the keyboard mode to "TXT" 
  (using the panel button or pressing F6 / ScrollLock).
================================================================================
