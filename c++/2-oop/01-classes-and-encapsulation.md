# Chapter 4: Classes and Encapsulation

**Encapsulation** bundles data with the functions that operate on it and hides implementation details behind a stable interface.

## Defining a Class

```cpp
class BankAccount {
public:
    explicit BankAccount(std::string owner, double balance = 0.0)
        : owner_{std::move(owner)}
        , balance_{balance}
    {
        if (owner_.empty())
            throw std::invalid_argument("owner required");
        if (balance < 0.0)
            throw std::invalid_argument("negative balance");
    }

    void deposit(double amount) {
        if (amount <= 0.0)
            throw std::invalid_argument("deposit must be positive");
        balance_ += amount;
    }

    bool withdraw(double amount) {
        if (amount <= 0.0 || amount > balance_)
            return false;
        balance_ -= amount;
        return true;
    }

    double balance() const noexcept { return balance_; }
    const std::string& owner() const noexcept { return owner_; }

private:
    std::string owner_;
    double balance_;
};
```

### Access Specifiers

| Specifier | Meaning |
|-----------|---------|
| `public` | Accessible everywhere |
| `protected` | Class, derived classes, friends |
| `private` | Class and friends only |

**Invariant:** `balance_ >= 0` is maintained because all mutations go through `deposit` / `withdraw`.

## Class vs Struct

In C++, `class` and `struct` differ only in **default access**:

```cpp
struct Point {  // members public by default
    double x{};
    double y{};
};

class Node {    // members private by default
    int value_{};
};
```

Convention: **POD-like aggregates** → `struct`; **invariants to enforce** → `class`.

## Member Initialization

### Constructor Initializer List

Members initialize **in declaration order**, not list order:

```cpp
class Example {
    int a_;
    int b_;
public:
    Example(int x) : b_{x}, a_{b_} {}  // BUG: a_ uses uninitialized b_
};
```

Always list members in the same order they are declared.

### Default Member Initializers (C++11)

```cpp
class Config {
    int port_{8080};
    std::string host_{"localhost"};
public:
    Config() = default;
    explicit Config(int port) : port_{port} {}
};
```

### Delegating Constructors (C++11)

```cpp
class Rectangle {
    int w_, h_;
public:
    Rectangle(int side) : Rectangle{side, side} {}
    Rectangle(int w, int h) : w_{w}, h_{h} {}
};
```

## `explicit` Constructors

Prevent unintended implicit conversions:

```cpp
class Meters {
    double value_;
public:
    explicit Meters(double v) : value_{v} {}
};

void set_distance(Meters m);

// set_distance(5.0);     // error — no implicit double → Meters
set_distance(Meters{5.0}); // OK
```

## `= default` and `= delete`

```cpp
class NonCopyable {
public:
    NonCopyable() = default;
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
```

`= default` asks the compiler to generate the special member; `= delete` removes it from overload resolution.

## Getters and Setters — When?

**Prefer narrow interfaces:**

```cpp
// Good: behavior-oriented API
void set_volume(int percent);  // clamps 0–100 internally

// Avoid exposing mutable state without invariants
void set_balance(double b);    // allows negative balance
```

Return `const std::string&` from getters for read-only access without copy.

## `friend` — Use Sparingly

```cpp
class Matrix {
    friend Matrix operator*(const Matrix& a, const Matrix& b);
private:
    std::vector<double> data_;
};
```

Friends break encapsulation for specific functions/classes — typical for operators and test doubles.

## Static Members

```cpp
class IdGenerator {
public:
    static int next() {
        return ++counter_;
    }
private:
    static inline int counter_{0};  // C++17 inline static
};
```

Belong to the **class**, not each instance.

## Nested Types

```cpp
class Parser {
public:
    enum class Token { Identifier, Number, End };
    class Iterator { /* ... */ };
};
```

Use `enum class` for type-safe enumerations:

```cpp
enum class Color { Red, Green, Blue };
// Color c = 0;  // error
Color c = Color::Red;
```

## Value Semantics vs Reference Semantics

```cpp
// Value semantics — copy/move the whole object
Widget a = make_widget();
Widget b = a;        // independent copy (if copyable)

// Reference semantics — share identity
std::shared_ptr<Document> doc = std::make_shared<Document>();
auto alias = doc;    // same document
```

Modern C++ defaults to **value semantics** with optional shared ownership when needed.

## Afire Engine in Practice

Afire's ECS is built around **encapsulated entities** (`GameObject`) and **behavior components** (`GameComponent`).

`GameObject` hides its storage and exposes only intentional operations — you cannot copy or move an entity (identity is tied to a stable slot in `GameWorld`):

```cpp
// afire/include/afire/ecs/GameObject.hpp
class GameObject {
public:
    GameObject(const GameObject&) = delete;
    GameObject& operator=(const GameObject&) = delete;
    GameObject(GameObject&&) = delete;
    GameObject& operator=(GameObject&&) = delete;

    template<typename T, typename... Args>
    T* AddComponent(Args&&... args);  // type-safe factory

    template<typename T>
    T* GetComponent();  // query by compile-time type
};
```

`GameComponent` is the abstract base every component extends. It deletes copy operations (components belong to exactly one entity) and provides virtual lifecycle hooks:

```cpp
class GameComponent {
public:
    GameComponent(const GameComponent&) = delete;
    GameComponent& operator=(const GameComponent&) = delete;
    virtual ~GameComponent() = default;

    [[nodiscard]] virtual ComponentKind Kind() const noexcept = 0;
    virtual void OnAttach(GameObject& owner);
    virtual void OnUpdate(const FrameTiming& timing, GameObject& owner,
                          IEngineContext& context);
};
```

Concrete components like `MeshComponent` and `HealthComponent` are `final` classes that override `Kind()` and only the hooks they need — classic **composition over inheritance** at the entity level.

`enum class ComponentKind` provides strongly typed component IDs used by `GetComponent<T>()` without string lookups.

## Chapter Summary

- Classes enforce **invariants** through private data and public operations
- Use initializer lists, `explicit`, `= default`/`= delete` deliberately
- Minimize getters/setters; expose **behavior**
- Prefer `enum class` and static members with clear intent

**Next:** [Inheritance and Polymorphism](02-inheritance-and-polymorphism.md)
