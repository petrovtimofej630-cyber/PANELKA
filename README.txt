ПАНЕЛЬКА: сборка APK (Capacitor)

Нужно на компьютере: Node.js 18+, Android Studio (с Android SDK) и Java 17.

1. В этой папке:
     npm install
     npx cap add android
     npx cap sync android
2. Открой android/app/src/main/AndroidManifest.xml и внеси правки из файла
   AndroidManifest-добавить.txt (права на Bluetooth, альбомная ориентация).
3. Собери:
     npx cap open android
   В Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
   Готовый файл: android/app/build/outputs/apk/debug/app-debug.apk
   Установи его на оба телефона.
4. Для Bluetooth-игры: сначала спарь два телефона в настройках Android,
   потом на одном нажми «ПО BLUETOOTH» > «Создать игру», на втором «Подключиться».

Важно:
- Игра лежит в www/index.html, картинки в www/img. Обновил игру: подмени index.html и выполни npx cap sync android.
- Bluetooth в APK я не проверял на реальных телефонах. Если связь не пойдёт, пришли текст ошибки из игры, подправлю.
- Звук запускается после первого нажатия на экран (так устроен Android WebView).

=== БЕЗ КОМПЬЮТЕРА: сборка в браузере через GitHub ===
1. Зарегистрируйся на github.com (бесплатно), создай новый репозиторий (Private).
2. Загрузи в него ВСЁ содержимое этого архива (Add file > Upload files),
   вместе с папкой .github. Если телефон не даёт загрузить скрытую папку .github,
   создай файл вручную: Add file > Create new file, имя .github/workflows/build.yml,
   и вставь туда содержимое из этого файла.
3. Вкладка Actions > "Build APK" > Run workflow. Через 5-10 минут сборка зелёная.
4. Открой запуск, внизу Artifacts > panelka-apk, скачай zip, внутри app-debug.apk.
5. Установи APK (разреши установку из неизвестных источников).
