ПЯТНАШКИ — ГОТОВЫЙ ПРОЕКТ ANDROID STUDIO

В проекте уже лежит игра, Android-оболочка, манифест и настройки сборки.
Интернет приложению не нужен. Package ID: com.playlab.neonslide

КАК СОБРАТЬ APK
1. Распакуйте папку NeonSlide на компьютере.
2. Откройте Android Studio → Open → выберите именно папку NeonSlide.
3. Дождитесь Gradle Sync. Если Android Studio предложит установить Android SDK Platform 35, согласитесь.
   Требуется JDK 17 (используйте встроенный JBR Android Studio).
4. Для APK: Build → Build Bundle(s) / APK(s) → Build APK(s).
5. APK появится в app/build/outputs/apk/debug/app-debug.apk.
   Его можно скопировать на телефон и установить (разрешив установку из этого источника).

ДЛЯ ПУБЛИКАЦИИ В RuStore
Build → Generate Signed Bundle / APK → APK (либо Android App Bundle, если RuStore просит AAB).
Создайте keystore, сохраните файл и пароли в надёжном месте: обновления приложения должны
подписываться тем же ключом. Debug APK предназначен только для тестирования.

Не удаляйте app/src/main/assets/index.html: это сама игра.
