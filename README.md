[README.md](https://github.com/user-attachments/files/37027606/README.md)
# Metadata

[English](#english) · [Русский](#русский) · [Тоҷикӣ](#тоҷикӣ)

**v1.3** · Android · Kotlin · Jetpack Compose · [MIT License](https://opensource.org/license/mit/)

## English

Metadata lets you inspect file properties on Android, edit photo metadata and remove selected EXIF fields before sharing a copy. The original stays intact.

### Remove location data from a photo

1. Tap **+ Add files** and choose a JPEG, PNG or WebP image.
2. Open the image in **Recent files**. In **Fields**, search for `GPS` to see what the photo contains.
3. Open **Privacy**, turn on **Location** and tap **Save cleaned copy**.
4. Choose a destination. Reopen the saved copy and check its GPS fields before sharing.

> Cleanup affects only the selected EXIF fields. XMP, embedded previews and other data may remain in the file.

### Supported files

| File type | What you can do |
| --- | --- |
| JPEG, PNG, WebP | Search EXIF, edit 11 fields and remove selected groups |
| Other images | Read tags supported by AndroidX ExifInterface |
| Audio and video | View metadata available through Android |
| DOCX, XLSX, PPTX, DOCM, XLSM, PPTM, ODT, ODS, ODP | Read embedded document properties |
| Other files | View the name, type, size and modification date when available |

### Editing and recent files

- In **Fields**, change the author, copyright, description, camera details or dates, then tap **Save edited copy**. Text fields accept printable ASCII. Enter dates as `YYYY:MM:DD HH:MM:SS`.
- Select up to 100 files per session. Hold a recent file for **2 seconds**, tap any others and choose **Remove from recents**. **Clear list** removes all entries. Both actions leave the files on your device.
- The language menu offers English (US), Russian and Tajik. The first launch uses English. The app remembers your choice.

### Privacy

Metadata processes files on your device and requests no internet permission. If you select a cloud file, its provider may need a connection to retrieve it.

### Build from source

Open the project root in Android Studio. The project targets Android SDK 37, requires Android 7.0 (API 24) or later and uses JDK 25 for the Gradle daemon. Run the wrapper from the project root.

**Windows**

```powershell
.\gradlew.bat assembleDebug
```

**macOS / Linux**

```sh
sh ./gradlew assembleDebug
```

**APK** — `app/build/outputs/apk/debug/app-debug.apk`

### License

[MIT License](https://opensource.org/license/mit/)

[↑ Back to top](#metadata)

---

## Русский

Metadata показывает свойства файлов на Android и позволяет редактировать сведения о фотографиях. Перед отправкой снимка можно убрать выбранные поля EXIF и сохранить отдельную копию. Оригинал останется без изменений.

### Как убрать геолокацию со снимка

1. Нажмите **+ Добавить** и выберите изображение JPEG, PNG или WebP.
2. Откройте снимок в разделе **Недавние файлы**. На вкладке **Поля** введите в поиск `GPS`, чтобы посмотреть, какие координаты записаны в файле.
3. На вкладке **Очистка** включите **Геопозиция** и нажмите **Сохранить очищенную копию**.
4. Выберите папку. Перед отправкой откройте сохранённую копию и снова проверьте поля GPS.

> Очистка затрагивает только выбранные поля EXIF. В файле могут остаться данные XMP, встроенные миниатюры и другие сведения.

### Поддерживаемые файлы

| Тип файла | Возможности |
| --- | --- |
| JPEG, PNG, WebP | Поиск по EXIF, редактирование 11 полей и удаление выбранных групп |
| Другие изображения | Просмотр тегов, которые поддерживает AndroidX ExifInterface |
| Аудио и видео | Просмотр метаданных, доступных через Android |
| DOCX, XLSX, PPTX, DOCM, XLSM, PPTM, ODT, ODS, ODP | Просмотр встроенных свойств документа |
| Остальные файлы | Имя, тип, размер и дата изменения, если они доступны |

### Редактирование и недавние файлы

- На вкладке **Поля** измените автора, сведения об авторских правах, описание, данные камеры или даты. Нажмите **Сохранить копию**. Текстовые поля принимают печатные символы ASCII. Формат даты — `ГГГГ:ММ:ДД ЧЧ:ММ:СС`.
- За сеанс можно выбрать до 100 файлов. Удерживайте файл **2 секунды**, отметьте остальные касанием и нажмите **Убрать из недавних**. Кнопка **Очистить список** убирает все записи. В обоих случаях файлы остаются на устройстве.
- При первом запуске интерфейс открывается на английском (США). В меню можно выбрать русский или таджикский. Приложение запомнит выбор.

### Конфиденциальность

Metadata обрабатывает файлы на устройстве и не запрашивает доступ к интернету. Если выбрать файл из облака, для его загрузки облачному сервису может потребоваться подключение.

### Сборка из исходного кода

Откройте корневую папку проекта в Android Studio. Для сборки нужны Android SDK 37 и JDK 25 для Gradle. Приложение поддерживает Android 7.0 (API 24) и выше. Выполните команду из корневой папки проекта.

**Windows**

```powershell
.\gradlew.bat assembleDebug
```

**macOS / Linux**

```sh
sh ./gradlew assembleDebug
```

**APK** — `app/build/outputs/apk/debug/app-debug.apk`

### Лицензия

[MIT License](https://opensource.org/license/mit/)

[↑ Наверх](#metadata)

---

## Тоҷикӣ

Metadata хосиятҳои файлҳоро дар Android нишон медиҳад ва имкон медиҳад, ки маълумоти аксҳоро таҳрир кунед. Пеш аз фиристодани акс шумо метавонед майдонҳои интихобшудаи EXIF-ро пок карда, нусхаи алоҳида сабт кунед. Файли аслӣ бетағйир мемонад.

### Чӣ тавр маълумоти ҷойгиршавиро аз акс пок кардан мумкин аст

1. Тугмаи **+ Илова**-ро пахш кунед ва аксеро дар формати JPEG, PNG ё WebP интихоб намоед.
2. Аксро аз бахши **Файлҳои охирин** кушоед. Дар бахши **Майдонҳо** калимаи `GPS`-ро ҷустуҷӯ кунед, то координатаҳои дар акс сабтшударо бинед.
3. Дар бахши **Поксозӣ** имкони **Ҷойгиршавӣ**-ро фаъол кунед ва **Сабти нусхаи покшуда**-ро пахш намоед.
4. Ҷузвдонро интихоб кунед. Пеш аз фиристодан нусхаи сабтшударо кушоед ва майдонҳои GPS-ро аз нав санҷед.

> Танҳо майдонҳои интихобшудаи EXIF пок мешаванд. Маълумоти XMP, тасвирҳои хурди дарунсохт ва маълумоти дигар метавонанд дар файл боқӣ монанд.

### Форматҳои дастгиришаванда

| Навъи файл | Имкониятҳо |
| --- | --- |
| JPEG, PNG, WebP | Ҷустуҷӯ дар EXIF, таҳрири 11 майдон ва пок кардани гурӯҳҳои интихобшуда |
| Аксҳои дигар | Дидани барчаспҳое, ки AndroidX ExifInterface дастгирӣ мекунад |
| Аудио ва видео | Дидани метамаълумоте, ки Android дастрас мекунад |
| DOCX, XLSX, PPTX, DOCM, XLSM, PPTM, ODT, ODS, ODP | Дидани хосиятҳои дар ҳуҷҷат сабтшуда |
| Файлҳои дигар | Ном, навъ, андоза ва санаи тағйир, агар дастрас бошанд |

### Таҳрир ва файлҳои охирин

- Дар бахши **Майдонҳо** номи муаллиф, ҳуқуқи муаллиф, тавсиф, маълумоти камера ё санаҳоро тағйир диҳед. Сипас **Сабти нусха**-ро пахш кунед. Майдонҳои матнӣ танҳо аломатҳои чопшавандаи ASCII-ро қабул мекунанд. Формати сана — `YYYY:MM:DD HH:MM:SS`.
- Дар як ҷаласа то 100 файлро интихоб кардан мумкин аст. Барои интихоби файл онро **2 сония** пахш карда нигоҳ доред. Барои интихоби файлҳои дигар ба онҳо як бор расед. Бо **Аз рӯйхати охирин бардоштан** файлҳои интихобшударо аз рӯйхат хориҷ кунед. **Тоза кардани рӯйхат** ҳамаи сабтҳоро пок мекунад. Дар ҳар ду ҳолат файлҳо дар дастгоҳ мемонанд.
- Ҳангоми оғози аввал забони барнома англисӣ (ИМА) аст. Аз меню забони русӣ ё тоҷикиро интихоб карда метавонед. Барнома интихоби шуморо дар хотир нигоҳ медорад.

### Махфият

Metadata файлҳоро дар худи дастгоҳ коркард мекунад ва барои истифодаи интернет иҷозат намепурсад. Агар файлро аз анбори абрӣ интихоб кунед, барои боргирии он хидмати абрӣ метавонад ба интернет ниёз дошта бошад.

### Сохтани барнома аз рамзи манбаъ

Ҷузвдони асосии лоиҳаро дар Android Studio кушоед. Барои сохтани барнома Android SDK 37 ва барои Gradle JDK 25 лозиманд. Барнома дар Android 7.0 (API 24) ва версияҳои навтар кор мекунад. Фармонро аз ҷузвдони асосии лоиҳа иҷро кунед.

**Windows**

```powershell
.\gradlew.bat assembleDebug
```

**macOS / Linux**

```sh
sh ./gradlew assembleDebug
```

**APK** — `app/build/outputs/apk/debug/app-debug.apk`

### Иҷозатнома

[MIT License](https://opensource.org/license/mit/)

[↑ Ба боло](#metadata)
