<div align="center">
  <img src="./LocalVoice-icon.png" width="104" height="104" alt="Local Voice Studio Live">
  <h1>Local Voice Studio Live</h1>
  <p><strong>Озвучивайте сообщения из чата своим голосом</strong></p>
  <p>Публичная бета 1.0.1 · Android 13 и новее · ARM64 · Создатель · N9</p>
  <p><a href="#english">English</a> · <a href="#setup">Установка</a> · <a href="#voice">Настройка голоса</a> · <a href="#feedback">Обратная связь</a></p>
</div>

Local Voice Studio Live читает русскоязычные сообщения зрителей вслух. Запишите короткую фразу, настройте звучание и выберите Studio в pocketChat как движок синтеза речи Android. Профиль голоса создаётся на устройстве. Аккаунт Studio, подписка и оплата за сообщения не нужны.

<a id="setup"></a>
## Установка и обновление

В разделе **Releases → 1.0.1 Public Beta → Assets** скачайте **LocalVoice-1.0.1.zip** размером около 35 МБ. Для установки нужен именно этот архив. Варианты с пометкой Source code содержат файлы репозитория.

- **Первая установка.** Распакуйте ZIP и откройте APK. В «Студии» один раз скачайте русскую модель объёмом около 217 МБ.
- **Обновление с Live 1.0.0.** Вне эфира откройте «Студия → Обновления → Обновить приложение → Из файла». Выберите ZIP и подтвердите обновление в Android. Оставьте прежнюю версию установленной, чтобы сохранить профили и настройки.
- **Участие в бете.** Скачивайте бета-версии вручную. Встроенный поиск обновлений на GitHub ориентирован на стабильные выпуски.

<details>
<summary>Проверить SHA-256 установочного ZIP</summary>

`79f9e914048f4a5dbd92aefd2a3eb70f0eff439b411411c770b347ac06c7446d`

</details>

<a id="voice"></a>
## Настройка голоса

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

## Как подключить pocketChat

В Studio включите озвучку и откройте **Чаты → pocketChat → Разрешить**. В pocketChat выберите **TTS → Provider → On-Device → Local Voice Studio Live**. Выберите русский язык и нажмите **Preview**. Если доступна только системная настройка, выберите Studio в параметрах синтеза речи Android и проверьте System Default.

Речь синтезируется локально после загрузки модели. Для получения живого чата нужен интернет. Микрофон нужен для записи нового образца. Для импорта можно выбрать готовый файл.

<a id="feedback"></a>
## Помогите проверить бету

Отправьте «Да», затем «Привет, как ты? Как дела? Как там у тебя здоровье?». Проверьте начало речи и последнее слово. Ориентир до трёх секунд зависит от устройства, сети и очереди. Отдельно интересуют результаты на телефонах с 4 ГБ памяти и при подключении Bluetooth.

Если что-то пошло не так, откройте **Issues → New issue**. Укажите модель устройства, версию Android, способ подключения и шаги для повтора. Для ошибки импорта укажите формат файла. Для импорта проверен WAV PCM 16 бит. MP3 и M4A зависят от декодеров устройства. Не прикладывайте личные записи, содержимое чата и данные аккаунтов.

<a id="english"></a>
## English

**Local Voice Studio Live** reads Russian chat messages aloud on Android using a local voice profile. It works with pocketChat through Android text to speech. The interface supports English and Russian. Speech synthesis is in Russian. No Studio account, subscription or per-message fee is required.

1. On Android 13 or later with an ARM64 processor, download **LocalVoice-1.0.1.zip** from **Releases → Assets**. Extract it and open the APK. To update Live 1.0.0 in place, select the ZIP in **Studio → Updates → Update Studio → From file**.
2. Download the speech model once, about 217 MB. Record your voice or import a 3–10 second selection. Use your own voice or obtain permission first. Compare the original with the cleaned sample before saving.
3. Try **Audio → Speed** and **Voice character → Pitch** independently. Enable pocketChat under **Chats**, then select **On-Device → Local Voice Studio Live** in pocketChat and press **Preview**.
4. Tell us in **Issues** how quickly speech starts, whether long messages reach the last word and how noisy recordings sound. Include your device and Android version. Please keep recordings and personal data private.

## Компоненты / Credits

- [Shtorm-PocketTTS-RU](https://huggingface.co/ArtShtorm/Shtorm-PocketTTS-RU) by ArtShtorm, based on [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) by Kyutai. [Q8 conversion](https://huggingface.co/kvark128/PocketTTS-RU-fast-phonon) by kvark128, used unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Vosk small Russian model](https://huggingface.co/alphacep/vosk-model-small-ru) by Alpha Cephei. Additional third-party notices are included in the APK under `assets/licenses`.
