# Chapter: Behavioral Patterns

**Behavioral patterns** distribute responsibility between objects — algorithms, notifications, and state transitions.

## Strategy

Swap algorithms at runtime:

```cpp
class ISortStrategy {
public:
    virtual void sort(std::vector<int>& data) = 0;
    virtual ~ISortStrategy() = default;
};

class QuickSort : public ISortStrategy {
public:
    void sort(std::vector<int>& data) override { /* ... */ }
};

class Sorter {
    std::unique_ptr<ISortStrategy> strategy_;
public:
    void set_strategy(std::unique_ptr<ISortStrategy> s) {
        strategy_ = std::move(s);
    }
    void run(std::vector<int>& data) { strategy_->sort(data); }
};
```

**Modern:** `std::function<void(std::vector<int>&)>` or template parameter — avoid virtual when types known at compile time.

```cpp
template<typename Strategy>
void sort_with(std::vector<int>& v, Strategy s) { s(v); }
```

## Observer

```cpp
class IObserver {
public:
    virtual void on_event(std::string_view msg) = 0;
    virtual ~IObserver() = default;
};

class Subject {
    std::vector<IObserver*> observers_;
public:
    void subscribe(IObserver* o) { observers_.push_back(o); }
    void notify(std::string_view msg) {
        for (auto* o : observers_) o->on_event(msg);
    }
};
```

**Modern:** signals/slots libraries, or callbacks:

```cpp
class Event {
    std::vector<std::function<void(std::string_view)>> handlers_;
public:
    void connect(std::function<void(std::string_view)> h) {
        handlers_.push_back(std::move(h));
    }
    void emit(std::string_view msg) {
        for (auto& h : handlers_) h(msg);
    }
};
```

## Command

Encapsulate requests as objects:

```cpp
class ICommand {
public:
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual ~ICommand() = default;
};

class InsertText : public ICommand {
    Document& doc_;
    std::string text_;
    std::size_t pos_;
public:
    void execute() override { doc_.insert(pos_, text_); }
    void undo() override { doc_.erase(pos_, text_.size()); }
};

class CommandHistory {
    std::vector<std::unique_ptr<ICommand>> stack_;
public:
    void run(std::unique_ptr<ICommand> cmd) {
        cmd->execute();
        stack_.push_back(std::move(cmd));
    }
};
```

## State

```cpp
class VendingMachine;

class IState {
public:
    virtual void insert_coin(VendingMachine& m) = 0;
    virtual ~IState() = default;
};

class IdleState : public IState {
    void insert_coin(VendingMachine& m) override;
};

class VendingMachine {
    std::unique_ptr<IState> state_;
public:
    void set_state(std::unique_ptr<IState> s) { state_ = std::move(s); }
    void insert_coin() { state_->insert_coin(*this); }
};
```

**Modern alternative:** `std::variant<Idle, HasCoin, Dispensing>` + `visit` — no virtual overhead.

## Template Method

See OOP NVI — base class defines skeleton, derived override steps.

## Iterator

STL iterators **are** the Iterator pattern:

```cpp
for (auto it = v.begin(); it != v.end(); ++it) { /* ... */ }
```

## Visitor

Double dispatch on heterogeneous hierarchy — `std::visit` on `variant` often replaces classic Visitor in modern C++.

## Spark Engine in Practice

**Observer** — Spark's signal system is a lightweight observer pattern:

```cpp
// GameObject broadcasts to all sibling components
void GameObject::EmitSignal(SignalId id, const SignalPayload& payload,
                            GameComponent* sender);

// Each component overrides to react
virtual void OnSignal(GameObject& owner, SignalId id, const SignalPayload& payload);
```

`HealthComponent` emits `SignalId::Died` when HP reaches zero; `AnimationEventReceiver` listens for `SignalId::DamageApplied`. The sender is excluded from its own broadcast — no accidental self-notification.

**Strategy** — `IComponentSnapshotHandler` encapsulates serialize/deserialize logic per component kind. `ComponentSnapshotRegistry` picks the right strategy at runtime based on `ComponentKind`.

**State** — `FsmStateMachine` with `IFsmState` drives character animation (`Sprite2DCharacterAnimFsm`, `Character3DAnimFsm` components). Each state implements `OnEnter`, `OnUpdate`, `OnExit` — classic State pattern without `std::variant` (Spark uses virtual states for open-ended animation graphs).

**Template Method** — `UiElementBase::Measure()` calls protected `DoMeasure()` — invariant layout logic runs in the base; subclasses customize sizing.

**Object Pool** — `Platformer2D::BulletPool` reuses sprite bullets to avoid per-shot allocations:

```cpp
/** Object-pool of lightweight sprite bullets.
 *  Avoids per-shot allocations and keeps Simulate() predictable. */
class BulletPool final { /* ... */ };
```

This is the performance-motivated pattern from game engines: allocate once, reset and reuse.

## Chapter Summary

- **Strategy** — pluggable algorithms; consider `std::function` / templates
- **Observer** — pub/sub; use `function` callbacks
- **Command** — undo/redo queues
- **State** — `variant` + `visit` is modern alternative
- STL **iterators** embody Iterator pattern

**Next:** [Modern C++ Idioms](04-modern-cpp-idioms.md)
