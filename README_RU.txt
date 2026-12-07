FARMING SIMULATOR 27 MOBILE — Android-проект

Это исходный Android-проект-оболочка для запуска нашей браузерной 3D-демоверсии в полноэкранном Android WebView.

СБОРКА НА ТЕЛЕФОНЕ
1. Установи Code on the Go с официального сайта:
   https://appdevforall.org/code-on-the-go/
2. Скачай и распакуй FS27_Android_Project.zip в память телефона.
3. В Code on the Go выбери Open project / Open existing project и укажи папку FarmingSimulator27Mobile.
4. Дождись настройки Gradle и загрузки зависимости AndroidX WebKit.
5. В меню сборки выбери Build APK (обычно debug APK).
6. После сборки найди APK в панели Build/Artifacts и нажми Export, затем установи файл.

ВАЖНО
- Для первой синхронизации проекта нужен интернет.
- 3D-движок Three.js загружается с CDN, поэтому игре тоже нужен интернет.
- Это независимая фанатская демоверсия, не официальный продукт GIANTS Software.
- Если Code on the Go покажет ошибку Gradle, пришли скриншот — помогу исправить.

СБОРКА APK ЧЕРЕЗ ОБЛАКО GITHUB ACTIONS (БЕЗ УСТАНОВКИ IDE НА ТЕЛЕФОН)
1. Создай аккаунт на https://github.com/ и войди в него.
2. Нажми + -> New repository. Назови репозиторий FS27-Mobile. Выбери Private и нажми Create repository.
3. В репозитории нажми Add file -> Upload files.
4. Распакуй этот ZIP на телефоне и загрузи ВСЕ файлы и папки из папки FS27_Android_Project (включая скрытую папку .github). Если загрузчик не показывает .github, создай её вручную через Add file -> Create new file и укажи путь .github/workflows/android-apk.yml; вставь содержимое workflow из этой папки.
5. Нажми Commit changes.
6. Открой вкладку Actions, выбери Build Farming Simulator 27 Mobile APK и нажми Run workflow -> Run workflow.
7. Дождись зелёной галочки. Открой завершённый запуск и скачай артефакт Farming-Simulator-27-Mobile-APK. Внутри будет app-debug.apk.
8. Открой APK на телефоне и подтверди установку, если Android спросит разрешение на установку из этого источника.

Примечание: это тестовая debug-сборка, а не публикационная версия Google Play. Для загрузки проекта и скачивания APK нужен интернет и аккаунт GitHub. Не публикуй в репозитории личные данные или пароли.
