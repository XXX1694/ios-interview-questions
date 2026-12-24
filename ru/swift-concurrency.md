# Swift Concurrency: вопросы на собеседовании

async/await, Task, акторы, structured concurrency, AsyncSequence. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/swift-concurrency/)** · [Все темы по iOS](../README.ru.md#все-темы)

### 1. Чем конкурентность отличается от параллельности, а чем синхронное выполнение отличается от асинхронного?

Конкурентность означает, что несколько задач находятся в работе одновременно и могут чередоваться; параллельность означает, что они буквально выполняются в один момент на разных ядрах. Синхронный вызов заставляет вызывающего ждать результата, асинхронный даёт продолжить работу и отдаёт результат позже.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-the-difference-between-concurrency-and-parallelism-and-between/)

### 2. Что такое GCD, чем отличаются serial- и concurrent-очереди и чем `sync` отличается от `async`?

GCD (Grand Central Dispatch) представляет собой библиотеку Apple: вы отправляете замыкания в очереди, а система выполняет их на своём пуле потоков. Serial-очередь выполняет по одной задаче в порядке FIFO, concurrent запускает несколько сразу; `async` возвращается сразу, `sync` блокирует до конца замыкания.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-gcd-and-what-is-the-difference-between-serial-and-concurrent-queues/)

### 3. Как работает `async`/`await` в Swift и чем он отличается от completion handler’ов?

`async`-функция может приостановиться на каждом `await` и продолжить позже, а пока она приостановлена, она не держит поток. По сравнению с completion handler’ами код читается сверху вниз, ошибки идут через `try`/`catch`, а компилятор гарантирует, что результат придёт ровно один раз.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/how-does-async-await-work-in-swift/)

### 4. Как вызвать `async`-функцию из синхронного кода и можно ли вызывать синхронный код из `async`-функции?

Из синхронного кода запускают `Task { }` и делают `await` внутри него; синхронная функция возвращается сразу и напрямую результат не получает. В обратную сторону ничего не нужно: `async`-функция может вызвать любую синхронную функцию, если этот вызов не блокирует надолго.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62723)

### 5. Что выведет этот код, если `test()` вызван на главном потоке, и что изменится, если вызвать его с фоновой очереди?

```swift
func test() {
  print("A")
  DispatchQueue.main.async { print("B") }
  print("C")
  DispatchQueue.main.sync { print("D") }
  print("E")
}
test()   // called on the main thread
```

На главном потоке выведется `A`, `C`, и дальше всё встанет: `main.sync` ждёт, пока главная очередь выполнит `D`, а главная очередь занята выполнением самого `test()`, который ждёт; это deadlock, который libdispatch обычно превращает в краш.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62717)

### 6. Какие бывают классы Quality of Service и как они влияют на планирование?

QoS сообщает системе, насколько работа важна пользователю прямо сейчас, а система по нему выставляет приоритет потока, делит процессорное время и выбирает между производительными и энергоэффективными ядрами. Работа с низким QoS получает меньше CPU и под нагрузкой может откладываться надолго.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-are-the-quality-of-service-classes/)

### 7. Что такое `DispatchGroup` и когда его использовать?

`DispatchGroup` считает набор асинхронных задач и сообщает, когда все они закончились. Классический случай: запустить несколько запросов параллельно и обновить UI, когда вернулись все.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-dispatchgroup-and-when-do-you-use-it/)

### 8. Чем GCD отличается от `OperationQueue` и когда стоит выбрать `OperationQueue`?

`OperationQueue` служит надстройкой над GCD: она оборачивает работу в объекты `Operation` и добавляет зависимости, лимит конкурентности, отмену и наблюдаемое состояние; GCD просто выполняет замыкания. Её выбирают, когда работа складывается в граф шагов, который нужно упорядочить, ограничить или отменить целиком.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-the-difference-between-gcd-and-operationqueue/)

### 9. Чем race condition отличается от data race и от deadlock и как предотвратить каждую из проблем?

Гонка данных (data race) возникает, когда два потока одновременно обращаются к одной памяти, хотя бы один пишет, а синхронизации нет, и это неопределённое поведение. Race condition представляет собой логическую ошибку, когда результат зависит от тайминга даже при синхронизированном доступе. Deadlock возникает, когда потоки бесконечно ждут друг друга.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-the-difference-between-a-race-condition-a-data-race-and-a-deadlock/)

### 10. Что такое семафор, чем он отличается от мьютекса и когда `DispatchSemaphore` становится плохой идеей?

Семафор работает как счётчик, который пропускает до N потоков и блокирует остальные; мьютекс пускает в критическую секцию ровно один поток и имеет владельца: разблокировать его может только поток, который его захватил.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-a-semaphore-how-does-it-differ-from-a-mutex/)

### 11. Что такое structured concurrency и когда использовать `async let`, а когда task group?

Structured concurrency привязывает дочерние задачи к области видимости, которая их создала: пережить её они не могут, отмена идёт вниз, ошибки поднимаются вверх, а родитель ждёт все дочерние задачи. `async let` подходит для фиксированного числа дочерних задач, а task group подходит для числа, известного только в рантайме.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-structured-concurrency/)

### 12. Чем `Task { }` отличается от `Task.detached` и как определяется приоритет задачи?

`Task { }` наследует изоляцию актора, приоритет и task-local значения кода, который его создаёт; `Task.detached` не наследует ничего из этого и выполняется nonisolated со своим приоритетом. Ни тот, ни другой не являются дочерними задачами, поэтому отмена создавшего их кода их не отменяет.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-the-difference-between-task-and-task-detached/)

### 13. Как работает отмена задач в Swift Concurrency?

Отмена кооперативная: `cancel()` лишь выставляет флаг у задачи и всех её дочерних задач, и ничего не остановится, пока код не проверит этот флаг или не сделает `await` на API, которое проверит его само.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/how-does-task-cancellation-work-in-swift-concurrency/)

### 14. Найдите баг: после того как экран вызывает `stop()`, тикер продолжает дёргать API, а загрузка CPU резко растёт.

```swift
// api: a Sendable global whose fetchPrice() is async throws -> Decimal
@MainActor
final class PriceTicker {
  private var task: Task<Void, Never>?
  private(set) var price: Decimal = 0

  func start() {
    task = Task {
      while true {
        if let p = try? await api.fetchPrice() { price = p }
        try? await Task.sleep(for: .seconds(5))
      }
    }
  }
  func stop() { task?.cancel() }
}
```

`try?` проглатывает `CancellationError`, который должен остановить цикл. После `stop()` отменённый `Task.sleep` сразу бросает ошибку, она становится `nil`, и `while true` крутится вхолостую: горячий цикл грузит CPU и продолжает слать запросы.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62725)

### 15. `loadUser()` бросает ошибку через 0,1 с, а `loadPosts()` идёт 10 с: что будет с запросом постов и когда вернётся `loadScreen()`?

```swift
func loadScreen() async throws -> Screen {
  async let posts = api.loadPosts()   // takes 10 s
  async let user = api.loadUser()     // throws after 0.1 s
  let u = try await user
  let p = try await posts
  return Screen(user: u, posts: p)
}
```

Ошибка всплывает на `try await user`, и перед выходом из функции Swift неявно отменяет `posts` и дожидается его, поэтому `loadScreen()` бросит ошибку только тогда, когда задача постов свернётся: почти сразу, если `loadPosts` уважает отмену, и через все 10 с, если игнорирует.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62707)

### 16. Нужно скачать 500 картинок, но не больше 5 одновременно: как ограничить конкурентность в task group?

Заполните группу 5 дочерними задачами, а потом каждый раз, когда одна завершается (`next()` возвращает результат), добавляйте следующую, и в работе никогда не будет больше 5.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62706)

### 17. Как добавить таймаут к `await`-вызову, если у API нет параметра таймаута?

Устройте гонку операции с `Task.sleep` в throwing task group: берите ту дочернюю задачу, которая закончится первой, и отменяйте вторую. Если первым закончится сон, он бросит вашу ошибку таймаута.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62708)

### 18. Что такое актор, как он предотвращает гонки данных и почему его методы снаружи вызываются через `await`?

Актор представляет собой ссылочный тип, который защищает своё изменяемое состояние: в нём одновременно выполняется только один фрагмент кода, на собственном последовательном executor’е. Снаружи к нему обращаются через `await`, потому что вызову, возможно, придётся подождать, пока актор освободится.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-an-actor-how-does-it-prevent-data-races/)

### 19. Что гарантирует `@MainActor`, почему не стоит помечать им всё подряд и как увести работу с него?

`@MainActor` является глобальным актором, чьим executor’ом служит главный поток: помеченный код гарантированно выполняется там, а вызывающие из других доменов изоляции обязаны делать `await`. Он для состояния UI, а не для работы: всё, что он покрывает, идёт по одному куску за раз на потоке, который рисует UI.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-does-mainactor-guarantee-why-not-mark-everything-with-it/)

### 20. Что такое `Sendable` и какие типы соответствуют ему автоматически?

Маркерный протокол `Sendable` означает, что значение можно безопасно передавать между доменами конкурентности (задачами, акторами) без гонки данных. В режиме Swift 6 компилятор проверяет это на каждом таком пересечении и отклоняет код, который делил бы незащищённое изменяемое состояние.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-is-sendable-and-which-types-conform-to-it-automatically/)

### 21. Как обернуть API на completion handler’ах в `async`/`await` и чем checked-continuation отличается от unsafe?

Вызовите `withCheckedThrowingContinuation`, запустите внутри legacy-вызов и возобновите continuation ровно один раз из колбэка; ожидающая задача остаётся приостановленной до этого момента. Checked-continuation проверяет это «ровно один раз» в рантайме, а unsafe не проверяет.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/how-do-you-wrap-a-completion-handler-api-in-async-await/)

### 22. Что такое `AsyncSequence` и `AsyncStream` и когда их использовать?

`AsyncSequence` описывает последовательность, элементы которой приходят со временем и потребляются через `for await`; `AsyncStream` даёт готовую реализацию, которую вы собираете сами, чтобы превратить колбэки, делегаты или нотификации в такую последовательность.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/what-are-asyncsequence-and-asyncstream/)

### 23. Этот актор всё равно скачивает одну и ту же картинку дважды, когда её одновременно просят два view: почему и как это исправить?

```swift
// downloader: a Sendable global dependency whose fetch(_:) is async
actor ImageCache {
  private var cache: [URL: UIImage] = [:]

  func image(for url: URL) async throws -> UIImage {
    if let cached = cache[url] { return cached }
    let image = try await downloader.fetch(url)   // suspension point
    cache[url] = image
    return image
  }
}
```

Акторы реентерабельны: на `await` актор освобождается, выполняется второй вызов, видит, что кэш всё ещё пуст, и запускает свою загрузку. Изоляция защищает состояние между точками приостановки, но не поверх них.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62724)

### 24. Что такое cooperative thread pool и почему его блокировка через `DispatchSemaphore.wait()` или `Thread.sleep` считается багом?

Swift Concurrency выполняет задачи на кооперативном пуле, где примерно по одному потоку на ядро CPU, и рассчитывает, что каждая задача либо выполняется, либо приостанавливается. Поток, заблокированный в `wait()` или `Thread.sleep`, потерян для пула, и ничто его не заменит.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/#q-62703)

### 25. Как защитить общее изменяемое состояние (актор, lock или serial-очередь) и как выбрать между ними?

Актор выбирают, когда вызывающие асинхронные и внутри секции нужен `await`; lock (`Mutex`, `OSAllocatedUnfairLock`) подходит, когда доступ короткий, синхронный и частый; serial-очередь уместна внутри GCD-кода. Все три сериализуют доступ; различаются тем, приостанавливаются вызывающие или блокируются, и ценой.

[Полный ответ →](https://irbisa.com/ru/topic/swift-concurrency/how-do-you-protect-shared-mutable-state-actor-lock-or-serial-queue/)
