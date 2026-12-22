MARVEL WATCHLIST — проект Android-приложения

В проект включён текущий HTML-кинотрекер MARVEL (37 фильмов).
Оболочка Android открывает его в WebView. JavaScript и DOM Storage включены,
поэтому отметки просмотра сохраняются в локальном хранилище приложения.
Для загрузки постеров требуется интернет.

Как собрать APK:
1. Распакуйте архив.
2. Откройте папку Marvel_Android_Project в Android Studio.
3. Дождитесь синхронизации Gradle и установки Android SDK 35 (если потребуется).
4. Выберите Build → Build Bundle(s) / APK(s) → Build APK(s).
5. APK появится в app/build/outputs/apk/debug/app-debug.apk.

Важно: это исходный Android Studio проект, а не готовый APK.
В текущей среде нет Android SDK и Gradle, поэтому собрать и проверить APK здесь
не получилось. Код оболочки и HTML включены в архив.
