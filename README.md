# Интерфейсы в Go

## 1. Что такое интерфейс

* Интерфейс — это **абстрактный тип**, который описывает только поведение (набор методов), но не хранит данных.
* В Go тип считается реализующим интерфейс, если он **имплементирует все его методы** — явно это указывать не нужно.

```go
type Shape interface {
    Area() float64
}
```

> Ключевой момент: в Go нет `implements` или `extends`, всё строится на *утиная типизации* (duck typing).

---

## 2. Утиная типизация

Go проверяет **поведение**, а не объявление.
Если тип «умеет» выполнять методы интерфейса — он удовлетворяет интерфейсу.

```go
type Speaker interface {
    Say(msg string)
}

type Person struct {
    Name string
}

func (p Person) Say(msg string) {
    fmt.Println(p.Name + ": " + msg)
}
```

> Здесь `Person` автоматически стал `Speaker`. Мы не писали `implements`.

---

## 3. Композиция интерфейсов

Интерфейсы можно объединять:

```go
type Reader interface {
    Read() string
}
type Writer interface {
    Write(data string)
}

type ReadWriter interface {
    Reader
    Writer
}
```

> Это похоже на множественное наследование, но без его проблем.
> Это активно используется в стандартной библиотеке (`io.Reader`, `io.Writer`, `io.ReadWriter`).

---

## 4. Пустой интерфейс

`interface{}` может хранить **любое значение**, так как у него нет методов.

```go
func describe(i interface{}) {
    fmt.Printf("Type: %T, Value: %v\n", i, i)
}
```

В Go 1.18+ для обобщённых функций чаще используют `any` (синоним `interface{}`).

---

## 5. Приведение типов

Иногда нужно вернуть исходный тип:

```go
var i interface{} = "hello"

// Паника, если не string
s := i.(string)

// Безопасное приведение
if s, ok := i.(string); ok {
    fmt.Println("Converted:", s)
}
```

---

## 6. Type switch

Удобный способ обработки разных типов:

```go
func handle(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Println("int:", v)
    case string:
        fmt.Println("string:", v)
    default:
        fmt.Println("unknown")
    }
}
```

---

## 7. Внутреннее устройство интерфейсов

Интерфейс внутри хранит:

1. **type** — конкретный тип значения
2. **value** — указатель на данные

Это объясняет:

* Почему `nil` интерфейс ≠ `nil` значение.
* Почему иногда происходят аллокации при передаче через интерфейс.

---

## 8. Практическое назначение интерфейсов

* Абстракция (например, `io.Reader`)
* Тестирование (замена реального репозитория на mock)
* Полиморфизм (работаем с разными типами одинаково)
* Упрощение расширения кода

---

## 9. Пример из практики

Репозиторий пользователей:

```go
type UserRepository interface {
    Create(u *User) (int, error)
    GetByID(id int) (*User, error)
}

type PostgresUserRepo struct {
    db *sql.DB
}

func (r *PostgresUserRepo) Create(u *User) (int, error) {
    // SQL insert ...
}
```

А в тестах можно подменить:

```go
type InMemoryUserRepo struct {
    data map[int]*User
}

func (r *InMemoryUserRepo) Create(u *User) (int, error) {
    id := len(r.data) + 1
    r.data[id] = u
    return id, nil
}
```

---

## 10. Производительность

* Вызов через интерфейс **чуть медленнее** прямого вызова метода.
* Может быть **дополнительная аллокация**.
* В реальной жизни это редко узкое место, но при профилировании можно заметить.

---