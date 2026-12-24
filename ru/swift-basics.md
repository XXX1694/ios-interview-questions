# Основы Swift: вопросы на собеседовании

Переменные, optional, типы, control flow, замыкания, value vs reference. Junior · 26 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/swift-basics/)** · [Все темы по iOS](../README.ru.md#все-темы)

### 1. В чём разница между `let` и `var` в Swift?

Константе `let` значение присваивается ровно один раз, а переменную `var` можно переприсваивать сколько угодно; по умолчанию пишут `let` и переходят на `var`, только когда значение действительно должно меняться.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-let-and-var-in-swift/)

### 2. Что такое Optional в Swift, как он устроен и как его безопасно развернуть?

Optional либо хранит значение, либо хранит `nil`, поэтому «значения может не быть» проверяет компилятор, а не падение в рантайме; `T?` служит сокращением для обобщённого enum `Optional<T>` с кейсами `.some(T)` и `.none`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-an-optional-in-swift-how-is-it-implemented/)

### 3. В чём разница между `if let` и `guard let`, и когда стоит использовать `guard`?

Оба разворачивают optional, но `if let` держит значение внутри своих фигурных скобок, а `guard let` делает его доступным до конца области видимости и требует, чтобы ветка `else` из этой области вышла.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-if-let-and-guard-let/)

### 4. Что выведет этот код и почему в первой строке появляется `Optional("Ada")`?

```swift
let name: String? = "Ada"
let bonus: Int? = 5

print("Hello, \(name)")
print("Hello, \(name ?? "guest")")
print(bonus ?? 0 + 1)
```

Код выведет `Hello, Optional("Ada")`, затем `Hello, Ada`, затем `5`: интерполяция optional печатает описание обёртки `Optional`, а `??` связывает слабее, чем `+`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62406)

### 5. Чем `String?` отличается от `String!` и почему `@IBOutlet`, объявленный как `UILabel!`, падает с «unexpectedly found nil»?

`String!` обозначает implicitly unwrapped optional: внутри тот же `Optional<String>`, но компилятор вставляет force unwrap везде, где значение используется как неопциональное, поэтому чтение при `nil` падает точно так же, как `!`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-string-and-string/)

### 6. В чём разница между типами-значениями и ссылочными типами в Swift?

Тип-значение копируется при присваивании и передаче в функцию, поэтому у каждой переменной свои данные; ссылочный тип разделяется, поэтому несколько переменных указывают на один экземпляр и видят изменения друг друга.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-value-types-and-reference-types-in-swift/)

### 7. В чём разница между `==` и `===` в Swift?

`==` спрашивает, равны ли два значения по содержимому, и приходит из протокола `Equatable`; `===` спрашивает, указывают ли две ссылки на один и тот же экземпляр класса.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62414)

### 8. В чём разница между `is`, `as`, `as?` и `as!`?

`is` проверяет тип значения в рантайме, `as?` пытается сделать даункаст и возвращает optional, `as!` делает даункаст принудительно и падает при неудаче, а простой `as` делает апкаст или бриджинг, безопасность которого компилятор может доказать.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62405)

### 9. В чём разница между `Any` и `AnyObject`?

`Any` может хранить значение любого типа, включая структуры, enum, optional и функции; `AnyObject` хранит только экземпляры классов, поэтому это ещё и ограничение для протоколов только для классов.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-any-and-anyobject/)

### 10. В чём разница между `Array`, `Set` и `Dictionary`, и как выбрать нужную коллекцию?

Выбирайте по задаче: `Array` хранит порядок и допускает дубликаты, `Set` хранит уникальные элементы с быстрым поиском, а `Dictionary` сопоставляет уникальные ключи значениям.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-array-set-and-dictionary/)

### 11. В чём разница между `map`, `compactMap` и `flatMap` в Swift?

`map` преобразует каждый элемент один к одному, `compactMap` преобразует и выбрасывает результаты `nil`, а `flatMap` превращает каждый элемент в последовательность и склеивает их все в один массив.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-map-compactmap-and-flatmap-in-swift/)

### 12. Чем цикл `for-in` отличается от `forEach` и почему `return` внутри `forEach` не останавливает перебор?

`forEach` вызывает замыкание для каждого элемента, поэтому `return` выходит только из текущего вызова, и перебор продолжается; `break` и `continue` в нём не компилируются. `for-in` является оператором языка: он поддерживает `break`, `continue`, `return` из внешней функции, фильтр `where` и `await`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-a-for-in-loop-and-foreach/)

### 13. Что умеет `switch` в Swift, чего не умеет `switch` в стиле C?

`switch` в Swift сопоставляет паттерны, а не только целые числа, обязан быть исчерпывающим и никогда не проваливается в следующий кейс, если не написать `fallthrough`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-can-swifts-switch-do-that-a-c-style-switch-cannot/)

### 14. Почему в Swift нельзя сложить `Int` и `Double` и чем отличаются `Float`, `Double` и `CGFloat`?

Swift никогда не преобразует числовые типы неявно, поэтому `Int` плюс `Double` даёт ошибку компиляции, пока вы не напишете `Double(count)`; `Float` 32-битный, `Double` 64-битный и используется по умолчанию, а `CGFloat` служит типом, в котором Core Graphics и UIKit хранят размеры.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/why-cant-you-add-an-int-to-a-double-in-swift/)

### 15. Что такое замыкание в Swift и это тип-значение или ссылочный тип?

Замыкание представляет собой блок кода, который можно сохранить в переменную и передавать дальше, и он помнит переменные той области, где был создан; замыкания, как и функции, относятся к ссылочным типам.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-a-closure-in-swift/)

### 16. В чём разница между `weak` и `unowned` и когда в замыкании нужен `[weak self]`?

Ни одна из них не удерживает объект: `weak` работает как optional, который становится `nil`, когда объект освобождён, а `unowned` неопционален и падает, если обратиться к нему после того, как объект исчез. Используйте `[weak self]` в escaping-замыкании, которым владеет сам `self`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-is-the-difference-between-weak-and-unowned/)

### 17. Как устроена обработка ошибок в Swift: `throws`, `try`, `try?`, `try!`, `do`/`catch` и `Result`?

Функция, которая может завершиться ошибкой, помечается `throws`, каждый её вызов помечается `try`, а ошибка либо обрабатывается в `do`/`catch`, либо передаётся вызывающему, так что возможность сбоя видна прямо в сигнатуре.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/how-does-error-handling-work-in-swift/)

### 18. Что выведет этот код и почему изменение элемента копии меняет и исходный массив?

```swift
final class Item {
  var title: String
  init(title: String) { self.title = title }
}

var original = [Item(title: "A"), Item(title: "B")]
var copy = original
copy[0].title = "Changed"
copy.append(Item(title: "C"))

print(original[0].title)
print(original.count)
```

Код выведет `Changed`, а затем `2`: сам массив скопировался, поэтому добавление в `copy` не трогает `original`, но оба массива хранят ссылки на одни и те же объекты `Item`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62411)

### 19. Найдите баг: нажатие «Добавить» на товар, который уже лежит в корзине, никогда не увеличивает его количество.

```swift
struct CartItem {
  let name: String
  var quantity: Int
}

final class Cart {
  private(set) var items: [CartItem] = []

  func add(_ name: String) {
    if var existing = items.first(where: { $0.name == name }) {
      existing.quantity += 1
    } else {
      items.append(CartItem(name: name, quantity: 1))
    }
  }
}
```

`if var existing = items.first(...)` привязывает копию структуры, поэтому `quantity += 1` меняет эту локальную копию, а в массиве остаётся старое значение: у каждого товара количество так и остаётся 1.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62419)

### 20. Что выведет этот код и что меняет список захвата `[value]`?

```swift
func demo() {
  var value = 1
  let captured = { print("captured:", value) }
  let copied = { [value] in print("capture list:", value) }

  value = 2
  captured()
  copied()
}

demo()
```

Код выведет `captured: 2`, а затем `capture list: 1`: обычное замыкание захватывает саму переменную и читает её в момент вызова, а список захвата копирует значение в момент создания замыкания.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62416)

### 21. Что выведет этот код и когда именно выполняется блок `defer`?

```swift
func demo() {
  var counter = 0
  func next() -> Int {
    defer { counter += 1 }
    return counter
  }
  print(next(), counter)
}

func order() {
  defer { print("A") }
  defer { print("B") }
  print("C")
}

demo()
order()
```

Код выведет `0 1`, затем `C`, `B`, `A`: блок `defer` выполняется при выходе из своей области видимости, уже после того, как возвращаемое значение вычислено, а несколько блоков `defer` выполняются в обратном порядке.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62410)

### 22. Что делает `inout` и чем это отличается от передачи экземпляра класса?

Параметр `inout` работает по схеме copy-in, copy-out: функция получает изменяемую копию вашей переменной и записывает её обратно при возврате, поэтому вызывающий видит изменение; аргумент передаётся с `&`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/what-does-inout-do/)

### 23. Почему в Swift нельзя написать `name[3]` для `String` и что такое `Substring`?

`Character` в Swift представляет собой графемный кластер, который может занимать несколько байт, поэтому нет способа за постоянное время перейти к четвёртому символу; у `String` намеренно нет целочисленного сабскрипта, и по строке перемещаются через `String.Index`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/why-cant-you-write-name-3-on-a-swift-string/)

### 24. `let rest = items.dropFirst()`, а затем `rest[0]` падает с «Index out of bounds», хотя `rest` не пустой. Почему?

`dropFirst` возвращает `ArraySlice`, который сохраняет индексы исходного массива, поэтому его первый элемент лежит по индексу 1, а не 0, и `rest[0]` действительно выходит за границы.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62412)

### 25. Три товара по 1.10 дают в чеке сумму 3.3000000000000003. Что пошло не так и в каком типе хранить деньги?

`Double` хранит двоичное число с плавающей точкой, и у значений вроде 1.1 или 0.1 нет точного двоичного представления, поэтому каждая операция добавляет крошечную ошибку, которая всплывает при печати результата; храните деньги в целых минорных единицах или в `Decimal`.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62409)

### 26. В чём разница между `assert`, `precondition` и `fatalError` и какие из них работают в Release-сборке?

`assert` проверяется только в Debug-сборке, `precondition` проверяется и в Debug, и в Release, а `fatalError` останавливает приложение всегда; выбирайте по тому, можно ли продолжать работу в продакшене, если допущение нарушено.

[Полный ответ →](https://irbisa.com/ru/topic/swift-basics/#q-62417)
