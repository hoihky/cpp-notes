# Chapter 6: Interfaces and Abstract Classes

An **abstract class** cannot be instantiated and defines a contract for derived classes. In C++, interfaces are typically **abstract classes with only pure virtual functions** and no data members.

## Pure Virtual Functions

```cpp
class ILogger {
public:
    virtual void log(std::string_view message) = 0;
    virtual ~ILogger() = default;
};
```

`= 0` makes the function **pure virtual**. The class is **abstract**:

```cpp
// ILogger logger;  // error — cannot instantiate
class ConsoleLogger : public ILogger {
public:
    void log(std::string_view message) override {
        std::println("[console] {}", message);
    }
};
```

## Interface Design in C++

C++ has no `interface` keyword. Convention:

```cpp
class IRepository {
public:
    virtual std::optional<User> find_by_id(UserId id) = 0;
    virtual void save(const User& user) = 0;
    virtual ~IRepository() = default;

    IRepository(const IRepository&) = delete;
    IRepository& operator=(const IRepository&) = delete;

protected:
    IRepository() = default;  // only derived may construct
};
```

| Practice | Reason |
|----------|--------|
| Pure virtual API | Forces implementation |
| Virtual destructor | Safe deletion through base pointer |
| Non-copyable interface | Identity-less contract |
| Protected constructor | Cannot instantiate base |

## Dependency Injection

```cpp
class UserService {
    IRepository& repo_;
    ILogger& logger_;
public:
    UserService(IRepository& repo, ILogger& logger)
        : repo_{repo}, logger_{logger} {}

    void register_user(std::string name) {
        logger_.log("registering " + name);
        repo_.save(User{std::move(name)});
    }
};

// Production
SqlRepository db;
ConsoleLogger log;
UserService service{db, log};

// Test
MockRepository mock;
NullLogger null_log;
UserService test_service{mock, null_log};
```

Depend on **abstractions** (`IRepository&`), not concretions (`SqlRepository`).

## Abstract Class with Shared Implementation

Not every base is a pure interface:

```cpp
class Document {
public:
    virtual ~Document() = default;
    virtual std::string serialize() const = 0;

    void save(const std::filesystem::path& path) const {
        std::ofstream out{path};
        out << serialize();
    }
protected:
    std::string metadata_;  // shared state — OK with care
};
```

Shared data in bases couples subclasses — prefer **composition** for shared state.

## Non-Virtual Interface (NVI) Idiom

Public non-virtual functions call private virtual hooks:

```cpp
class Game {
public:
    void play() {  // stable public API
        initialize();
        run_loop();   // calls virtual
        shutdown();
    }
    virtual ~Game() = default;
private:
    virtual void run_loop() = 0;
    void initialize() { /* common setup */ }
    void shutdown() { /* common teardown */ }
};
```

Benefits: invariant code runs always; virtual functions stay protected.

## `final` Classes

```cpp
class SecureLogger final : public ILogger {
    void log(std::string_view message) override { /* ... */ }
};
```

`final` prevents further derivation — useful for security-sensitive or sealed implementations.

## Interface Segregation

Split fat interfaces:

```cpp
// Bad — forces read-only clients to implement write
class IStorage {
    virtual void read() = 0;
    virtual void write() = 0;
};

// Better
class IReadable { virtual Data read() = 0; };
class IWritable { virtual void write(Data) = 0; };
```

Clients depend only on what they use.

## Concepts as Compile-Time Interfaces (C++20)

```cpp
template<typename T>
concept Logger = requires(T log, std::string_view msg) {
    { log.log(msg) } -> std::same_as<void>;
};

template<Logger L>
void audit(L& logger, std::string_view event) {
    logger.log(event);
}
```

**No vtable** — monomorphized at compile time. Use for templates; use virtual interfaces for runtime plugins.

## Comparison

| Virtual interface | Concepts |
|-------------------|----------|
| Runtime polymorphism | Compile-time |
| Stable ABI across DLLs | Header-only templates |
| Heap allocation typical | Stack / inline |
| Plugin systems | Generic algorithms |

## Spark Engine in Practice

The **Spark** game engine separates engine code from game code through pure virtual interfaces — a textbook application of **dependency inversion**.

`IGame` is the contract every demo and shipped game implements. The engine owns the main loop; your code only fills in the hooks:

```cpp
// spark/include/spark/engine/IGame.hpp
class IGame {
public:
    virtual ~IGame() = default;
    virtual void OnAttach(IEngineContext& context) = 0;
    virtual void OnDetach() = 0;
    virtual void OnUpdate(const FrameTiming& timing, IEngineContext& context) = 0;
    virtual void OnRender(IRenderFrame& frame, IEngineContext& context) = 0;
};
```

`Engine` stores the game as `UniquePtr<IGame>` — it never includes concrete demo headers:

```cpp
// spark/include/spark/engine/Engine.hpp
class Engine {
public:
    explicit Engine(UniquePtr<IGame> game);
    // ...
};
```

This mirrors the dependency-injection example above: production code passes a `Connect3Demo`, tests can pass a minimal stub, and the engine binary stays unchanged.

Spark also applies **interface segregation** at finer granularity:

- `IUiElement` — layout and painting for any UI control
- `IUiControlsFactory` — creates families of controls for one backend (native Spark UI vs Dear ImGui)
- `IComponentSnapshotHandler` — serializes one ECS component kind during scene save/load

Each interface is small and focused. Editor panels depend on `IEditorPanel`; physics shapes implement `IShape2D` with `Overlaps` and `Raycast` — clients never see unrelated methods.

## Chapter Summary

- Abstract classes define **contracts** via pure virtual functions
- Design **small, non-copyable** interfaces with virtual destructors
- NVI separates public API from customizable hooks
- Use **concepts** for template constraints; **virtual** for runtime plugins

**Next:** [Rule of Zero, Five, and Six](04-rule-of-zero-five-six.md)
