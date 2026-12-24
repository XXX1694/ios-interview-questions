# Сборка Xcode и модуляризация: вопросы на собеседовании

Таргеты, схемы, xcconfig, SPM, статическая и динамическая линковка, XCFramework, время сборки. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/ios-build-modularization/)** · [Все темы по iOS](../README.ru.md#все-темы)

### 1. Чем отличаются target, scheme и build configuration, и чем `.xcodeproj` отличается от `.xcworkspace`?

Target описывает один продукт сборки (приложение, фреймворк, тестовый бандл), build configuration представляет собой именованный набор build settings вроде `Debug` или `Release`, а scheme говорит, какие таргеты собирает каждое действие (Run, Test, Profile, Archive) и с какой конфигурацией.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67301)

### 2. Как выбрать минимальную версию iOS (deployment target) и как пользоваться новыми API, не поднимая её?

Берите самую старую версию iOS, на которой ещё сидит заметная доля ваших пользователей (обычно текущий мажорный релиз минус один-два), а новые API вызывайте за проверками `if #available` и аннотациями `@available`.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/how-do-you-choose-an-apps-minimum-deployment-target/)

### 3. Что такое сертификат подписи, provisioning profile и entitlements, и как они связаны между собой?

Сертификат доказывает, кто подписал приложение, entitlements перечисляют возможности, которые приложение заявляет (push, App Groups, общий Keychain), а provisioning profile представляет собой подписанное Apple разрешение, связывающее App ID, сертификаты, entitlements и (для разработки и Ad Hoc) конкретные устройства.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/what-are-a-signing-certificate-a-provisioning-profile-and-entitlements/)

### 4. Чем отличаются CocoaPods, Carthage и Swift Package Manager, и почему большинство команд перешли на SPM?

CocoaPods генерирует workspace и собирает поды из центрального репозитория спек, Carthage только собирает фреймворки, которые вы подключаете сами, а SPM является собственным менеджером зависимостей Apple, встроенным в Swift и Xcode: без отдельного инструмента и без сгенерированного workspace.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67321)

### 5. Что делает эта функция в Debug-сборке и в Release-сборке, и почему поведение различается?

```swift
func loadItem(id: Int?) -> String {
  assert(id != nil, "id is required")
  #if DEBUG
  print("loading \(String(describing: id))")
  #endif
  precondition((id ?? 0) >= 0, "negative id")
  return "item-\(id ?? -1)"
}

print(loadItem(id: nil))
```

В Debug `assert` не проходит, и приложение падает с «Assertion failed: id is required»; в Release `assert` вырезан при компиляции, а блока `#if DEBUG` не существует, поэтому вызов молча печатает `item--1`.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67309)

### 6. Зачем нужны `.xcconfig`-файлы и в каком порядке Xcode вычисляет build setting?

`.xcconfig` представляет собой текстовый файл с build settings, привязанный к конфигурации: настройки живут в строках, которые можно ревьюить и мержить, а не внутри `project.pbxproj`, который Xcode переписывает как машинный блоб и на котором две ветки обязательно сконфликтуют.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67302)

### 7. Что происходит, когда вы нажимаете Build в Xcode: от графа задач до подписанного приложения?

Система сборки Xcode превращает таргеты в граф зависимых задач, а затем для каждого таргета компилирует исходники, обрабатывает ресурсы, линкует один бинарник, собирает бандл, запускает скриптовые фазы и подписывает результат, причём параллельно везде, где позволяет граф.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/what-happens-when-you-press-build-in-xcode-from-the-task-graph-to-the-signed/)

### 8. Чем в `Package.swift` отличаются target, product и package dependency, и почему другой пакет не может импортировать ваш таргет?

Target задаёт один модуль, product определяет то, что пакет экспортирует наружу, package dependency указывает на другой пакет, который вы используете; ваш таргет снаружи не виден, пока его не включил library-продукт, сколько бы в нём ни было `public`.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67303)

### 9. Как Swift Package Manager выбирает версии зависимостей и почему `Package.resolved` нужно коммитить?

SwiftPM собирает требования к версиям от всех пакетов графа и выбирает одну версию на пакет (самую новую, которая удовлетворяет всем), а затем записывает точные версии и ревизии в `Package.resolved`. Именно закоммиченный файл заставляет каждую машину собирать один и тот же граф.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/how-does-swift-package-manager-resolve-dependency-versions/)

### 10. Что такое XCFramework и почему он заменил fat-фреймворки, собранные через `lipo`?

`.xcframework` представляет собой бандл, в котором рядом лежат сборки библиотеки под каждую платформу и вариант (устройство, симулятор, Mac Catalyst) плюс `Info.plist`, по которому Xcode выбирает нужную. Fat-фреймворк сливал всё в один бинарник через `lipo`, и это сломалось, когда симуляторы стали `arm64`.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67307)

### 11. SwiftLint и кодогенератор запускаются на каждой сборке, даже когда ничего не менялось: чего не хватает системе сборки и как это исправить?

Run Script-фазу без объявленных входных и выходных файлов невозможно признать актуальной, поэтому система сборки запускает её каждый раз, а если она пишет файл, который читает компилятор, перекомпилируется и всё, что ниже по графу.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67315)

### 12. Что такое app thinning и почему размер универсального `.ipa`, размер загрузки для устройства и размер после установки различаются?

App thinning означает, что App Store собирает из вашей загрузки вариант под каждое устройство: slicing оставляет одну архитектуру, один масштаб ассетов и подходящие GPU-ресурсы, поэтому пользователь скачивает сжатый вариант, намного меньший универсального `.ipa`, а устанавливает более крупный несжатый.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67314)

### 13. Что такое privacy manifest (`PrivacyInfo.xcprivacy`) и что будет со сборкой без него?

`PrivacyInfo.xcprivacy` представляет собой plist в составе приложения или SDK, который объявляет, какие данные собираются, есть ли трекинг, через какие домены он идёт и зачем вызываются API из списка «required reason». App Store Connect помечает сборку, которая использует эти API без объявленной причины, и выпустить её нельзя, пока причина не объявлена.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/what-is-a-privacy-manifest-privacyinfo-xcprivacy/)

### 14. Как сборка попадает из Xcode в App Store и что по пути происходит в TestFlight и на App Review?

Вы архивируете Release-сборку, подписываете её для дистрибуции и загружаете в App Store Connect, где она обрабатывается и может уйти тестировщикам TestFlight; затем вы привязываете её к версии приложения, отправляете на App Review и выпускаете вручную, автоматически или поэтапно.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/how-does-a-build-get-from-xcode-to-the-app-store/)

### 15. Как настроить CI/CD для iOS-приложения и как решить подпись кода на CI-машине?

CI запускает тот же `xcodebuild` (обычно через fastlane или Xcode Cloud) на macOS-раннере, и самое сложное здесь подпись: раннеру нужны приватный ключ distribution-сертификата и подходящий профиль, причём без участия чьего-то Mac или личного Apple ID.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67318)

### 16. Чем статическая линковка отличается от динамической на iOS и почему холодный запуск замедлился, когда двенадцать модулей стали динамическими фреймворками?

Статическая библиотека копируется в бинарник при линковке и ничего не стоит при запуске, а каждый встроенный динамический фреймворк является отдельным Mach-O-образом, который dyld должен найти, отобразить в память, пропатчить и инициализировать до `main`: на двенадцать фреймворков эта работа выполняется двенадцать раз.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67305)

### 17. В этом манифесте динамические фреймворки `Feed` и `Profile` оба зависят от `Analytics`: что пойдёт не так в рантайме и как это исправить?

```swift
let package = Package(
  name: "App",
  products: [
    .library(name: "Analytics", type: .static, targets: ["Analytics"]),
    .library(name: "Feed", type: .dynamic, targets: ["Feed"]),
    .library(name: "Profile", type: .dynamic, targets: ["Profile"]),
  ],
  targets: [
    .target(name: "Analytics"),  // holds AnalyticsTracker.shared
    .target(name: "Feed", dependencies: ["Analytics"]),
    .target(name: "Profile", dependencies: ["Analytics"]),
  ]
)
```

`Analytics` объявлен как `type: .static`, поэтому его код, включая `AnalyticsTracker.shared`, копируется и в `Feed`, и в `Profile`. В рантайме живут два независимых синглтона, а для Objective-C-классов консоль предупреждает «Class X is implemented in both … One of the two will be used. Which one is undefined.»

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67306)

### 18. Изменение одной строки в фича-модуле стоит двенадцати минут сборки: как выяснить, что на самом деле пересобирается, и исправить это?

Прежде чем винить компилятор, докажите, что пересобирается: правка одной строки, которая стоит минут, гораздо чаще упирается в граф зависимостей (что-то заставляет пересобираться много файлов или модулей), чем в один медленный файл.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/a-one-line-change-in-a-feature-module-costs-twelve-minutes-to-build/)

### 19. Все типы фича-пакета стали `public` только ради того, чтобы приложение собралось: чего это стоит и что модуль должен выставлять наружу?

`public` означает обещание, а не удобство: каждый публичный символ становится API, который придётся поддерживать работающим, а широкая поверхность позволяет любому файлу приложения лезть во внутренности модуля, и это ровно та связность, от которой модуль должен был защищать.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/every-type-in-a-feature-package-ended-up-public-just-to-make-the-app-compile/)

### 20. Checkout должен открывать редактор адреса из Profile, а Profile должен открывать платёжный экран из Checkout, и SwiftPM отвергает цикл: как его разорвать?

Ни одна фича не импортирует другую: вынесите нужный им контракт в интерфейсный модуль, от которого зависят обе, а реализации пусть связывает composition root приложения.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/checkout-must-open-profiles-address-editor-and-profile-must-open-checkouts/)

### 21. Что такое ABI stability и module stability и к чему обязывает SDK включённый `BUILD_LIBRARY_FOR_DISTRIBUTION`?

ABI stability позволяет скомпилированному бинарнику работать с Swift-рантаймом ОС; module stability позволяет бинарный фреймворк импортировать более новым компилятором. `BUILD_LIBRARY_FOR_DISTRIBUTION` даёт второе через library evolution и превращает каждое `public`-объявление в обещание.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67312)

### 22. Зачем большие команды генерируют Xcode-проект через Tuist или XcodeGen и как мигрировать проект на 200 таргетов, не замораживая работу над фичами?

Генераторы заменяют конфликтный `project.pbxproj` коротким манифестом, который можно ревьюить. Мигрируйте одним механическим, доказуемым шагом (сгенерируйте тот же проект, докажите, что он собирает идентичное приложение, удалите `.xcodeproj` из git) и перестраивайте таргеты только после этого.

[Полный ответ →](https://irbisa.com/ru/topic/ios-build-modularization/#q-67316)
