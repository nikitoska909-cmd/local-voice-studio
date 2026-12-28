<div align="center">
  <img src="./LocalVoice-icon.png" width="104" height="104" alt="Local Voice Studio Live">
  <h1>Local Voice Studio Live</h1>
  <p><strong>Озвучивайте сообщения зрителей своим голосом</strong></p>
  <p>Русская речь · Синтез на вашем устройстве · Бесплатно · Создатель N9</p>
  <p>
    <a href="https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/v1.0.1-beta.1/LocalVoice-1.0.1.zip"><img src="./docs/download-android.svg" width="286" alt="Скачать для Android · 1.0.1 Beta · ZIP · 35 МБ"></a>
    <a href="https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/pc-v0.1.0-alpha/LocalVoice-PC-0.1.0-alpha-win64.zip"><img src="./docs/download-windows.svg" width="286" alt="Скачать для Windows · 0.1.0 Alpha · ZIP · 202 МБ"></a>
  </p>
  <p><a href="#setup">Android и pocketChat</a> · <a href="#windows">Windows и OBS Studio</a> · <a href="#feedback">Обратная связь</a> · <a href="#english">English</a></p>
</div>

Запишите 3–10 секунд чистой речи или выберите отрывок из файла. Используйте свой голос или получите разрешение владельца записи. Профиль хранится на устройстве. Для озвучивания не нужны аккаунт Studio или подписка. Для получения сообщений с площадок нужен интернет.

<a id="setup"></a>
## Android 13 и новее · ARM64

[Скачать LocalVoice-1.0.1.zip](https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/v1.0.1-beta.1/LocalVoice-1.0.1.zip) · 35 МБ · [Описание бета-версии 1.0.1](https://github.com/nikitoska909-cmd/local-voice-studio/releases/tag/v1.0.1-beta.1)

- **Первая установка.** Распакуйте ZIP и откройте APK. В «Студии» один раз скачайте русскую модель объёмом около 217 МБ.
- **Обновление с Live 1.0.0.** Вне эфира откройте «Студия → Обновления → Обновить приложение → Из файла». Выберите ZIP и подтвердите обновление в Android. Оставьте прежнюю версию установленной, чтобы сохранить профили и настройки.
- **Участие в бете.** Скачивайте бета-версии вручную. Встроенный поиск обновлений на GitHub ориентирован на стабильные выпуски.

<a id="voice"></a>
### Настройка голоса на Android

1. В «Студия → Мои голоса» выберите «Записать голос» или «Добавить голос из файла». Используйте собственный голос или запись с разрешения владельца.
2. Для импорта подойдёт фрагмент на 3–10 секунд с одним говорящим. Студия анализирует первые две минуты файла. Измените выделенный участок вручную, если нужно. Сравните оригинал с обычным и сильным шумоподавлением. Музыка и другие голоса могут остаться.
3. Сохраните профиль. В разделе «Звук» измените темп, а в «Характер голоса» настройте высоту. Сравните результат кнопками «Прослушать голос» и «Прослушать оригинал».

| Что хочется изменить | Где регулировать |
| --- | --- |
| Скорость речи | Звук → Темп речи, от 0,70× до 1,50× |
| Насколько высоко или низко звучит голос | Характер голоса → Высота, от −12 до +12 полутонов |
| Глубина и яркость | Характер голоса → Бас и Тембр |
| Плотность звучания | Характер голоса → Насыщенность |

Начните с высоты +5 полутонов для более высокого голоса или −5 для более низкого. Оставьте темп 1,00× и прослушайте одну и ту же фразу. Скорость можно изменить отдельно. Предустановки необязательны. Изменение звучания не гарантирует анонимности.

### Как подключить pocketChat

В Studio включите озвучку и откройте **Чаты → pocketChat → Разрешить**. В pocketChat выберите **TTS → Provider → On-Device → Local Voice Studio Live**. Выберите русский язык и нажмите **Preview**. Если доступна только системная настройка, выберите Studio в параметрах синтеза речи Android и проверьте System Default.

Речь синтезируется локально после загрузки модели. Для получения живого чата нужен интернет. Микрофон нужен для записи нового образца. Для импорта можно выбрать готовый файл.

<a id="windows"></a>
## Windows 10 и 11 · x64

[Скачать LocalVoice-PC-0.1.0-alpha-win64.zip](https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/pc-v0.1.0-alpha/LocalVoice-PC-0.1.0-alpha-win64.zip) · 202 МБ · [Описание альфа-версии 0.1.0](https://github.com/nikitoska909-cmd/local-voice-studio/releases/tag/pc-v0.1.0-alpha)

**Ранняя альфа для тестирования.** Сборка без цифровой подписи. Не отключайте защиту Windows. Работа с реальными чатами и звуком OBS на Windows ещё требует проверки. Перед эфиром сделайте короткую запись и прослушайте её.

### Первый запуск

1. Распакуйте весь ZIP в отдельную папку. Запустите **LocalVoice.exe**. Оставьте рядом папки **model** и **runtime**. Модель уже в комплекте.
2. Во вкладке **Студия** нажмите **Записать голос** или **Добавить голос из файла**. Выберите фрагмент, укажите имя профиля, подтвердите разрешение на использование голоса и нажмите **Создать**.
3. Введите короткую фразу и нажмите **Озвучить**. Для проверки звука в OBS выполните шаги ниже.

### Как вывести звук в OBS Studio

1. На одном компьютере запустите Local Voice, затем OBS Studio. В приложении откройте **Чаты → Скопировать ссылку для OBS**.
2. В OBS выберите **Источники → + → Браузер**. Вставьте ссылку в поле URL и включите **Управление звуком через OBS** (Control audio via OBS).
3. В приложении нажмите **Чаты → Проверить звук в OBS**. Проверьте индикатор в микшере и звук в записи. Для других сцен добавьте тот же источник как существующий.

### Как подключить чаты

OBS сообщает о начале и конце эфира. Каждую площадку нужно подключить отдельно.

- **Twitch, YouTube и Kick.** Подключите каналы в [Streamer.bot](https://streamer.bot/). В **Servers/Clients → WebSocket Server** запустите локальный сервер. В приложении выберите **Чаты → Streamer.bot → Разрешить**.
- **TikTok LIVE.** Подключите канал в [TikFinity Desktop](https://tikfinity.zerody.one/tiktok/dapi) и включите **Чаты → TikTok LIVE → Читать чат**.

В режиме **Только во время эфира** озвучка чата начинается вместе с трансляцией. Обычная запись OBS этот режим не запускает. Кнопка проверки звука работает и без эфира.

В альфа-версии сообщения длиннее 280 символов пропускаются. Кнопка **Стоп** прерывает речь и очищает очередь. Подробные настройки и ограничения есть в файле **НАЧАТЬ.txt** внутри ZIP.

<details>
<summary>Проверить файлы для Android и Windows по SHA-256</summary>

**LocalVoice-1.0.1.zip**

`79f9e914048f4a5dbd92aefd2a3eb70f0eff439b411411c770b347ac06c7446d`

**LocalVoice-PC-0.1.0-alpha-win64.zip**

`7ff899d9b6993fae057071a9094c1dbfe6ad03539b073bf61579dd0405142cf9`

</details>

<a id="feedback"></a>
## Обратная связь

Отправьте в чат «Да», затем «Привет, как ты? Как дела? Как там у тебя здоровье?». Отметьте, через сколько секунд началась речь и прозвучало ли последнее слово. Задержка зависит от устройства, сети и очереди.

- [Сообщить об ошибке на Android](mailto:nikitoska909@gmail.com?subject=%D0%9E%D1%88%D0%B8%D0%B1%D0%BA%D0%B0%20%D0%B2%20Local%20Voice%20Studio%20Live%20Android%201.0.1%20Beta). Укажите модель устройства, версию Android, способ подключения и шаги для повтора. Если возникла ошибка импорта, напишите формат файла. Для импорта проверен WAV PCM 16 бит. MP3 и M4A зависят от декодеров устройства. Особенно полезны результаты на устройствах с 4 ГБ памяти и с Bluetooth-наушниками.
- [Сообщить об ошибке на Windows](mailto:nikitoska909@gmail.com?subject=%D0%9E%D1%88%D0%B8%D0%B1%D0%BA%D0%B0%20%D0%B2%20Local%20Voice%20Studio%20Live%20PC%200.1.0%20Alpha). Укажите версии Windows и OBS, платформу чата и шаги для повтора. Напишите, слышен ли голос в записи OBS.

Почта для связи — **nikitoska909@gmail.com**. Также можно [создать обращение в GitHub Issues](https://github.com/nikitoska909-cmd/local-voice-studio/issues/new). Не прикладывайте личные записи, содержимое чата, пароли или ключи трансляции.

## English

**Local Voice Studio Live** reads Russian chat messages aloud in your own voice. Speech runs on your device. No Studio account, subscription or per-message fee is required. Record your own voice or get the speaker’s permission. Choose 3–10 seconds of clean speech.

### Android 13+ · ARM64

[Download Android 1.0.1 Beta](https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/v1.0.1-beta.1/LocalVoice-1.0.1.zip) · 35 MB

1. Extract the ZIP and open the APK. To update Live 1.0.0 in place, select the ZIP in **Studio → Updates → Update Studio → From file**.
2. Download the speech model once (about 217 MB). Compare the original with the cleaned sample before saving. Adjust **Audio → Speed** and **Voice character → Pitch** independently.
3. Enable pocketChat under **Chats**, then select **On-Device → Local Voice Studio Live** in pocketChat and press **Preview**.

### Windows 10/11 · x64

[Download Windows 0.1.0 Alpha](https://github.com/nikitoska909-cmd/local-voice-studio/releases/download/pc-v0.1.0-alpha/LocalVoice-PC-0.1.0-alpha-win64.zip) · 202 MB

1. Extract the entire ZIP and run **LocalVoice.exe**. Keep the **model** and **runtime** folders beside it. The model is included. This early build is unsigned. Keep Windows protection enabled.
2. Create a voice profile in **Studio**. In **Chats**, copy the OBS link. Add a **Browser** source in OBS Studio, paste the URL and enable **Control audio via OBS**. Use **Test OBS audio** and listen to a short recording before going live.
3. OBS supplies stream status. Connect Twitch, YouTube or Kick through Streamer.bot, and TikTok LIVE through TikFinity Desktop. Test your own setup before streaming.

Report problems to **nikitoska909@gmail.com** or [GitHub Issues](https://github.com/nikitoska909-cmd/local-voice-studio/issues/new). Include your OS, chat platform, steps to reproduce, speech delay and whether the last word played. Keep recordings, account details and stream keys private.

## Компоненты / Credits

- [Shtorm-PocketTTS-RU](https://huggingface.co/ArtShtorm/Shtorm-PocketTTS-RU) by ArtShtorm, based on [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) by Kyutai. [Q8 conversion](https://huggingface.co/kvark128/PocketTTS-RU-fast-phonon) by kvark128, used unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Vosk small Russian model](https://huggingface.co/alphacep/vosk-model-small-ru) by Alpha Cephei. Third-party notices are in `assets/licenses` in the Android APK and in the `licenses` folder in the Windows ZIP.
