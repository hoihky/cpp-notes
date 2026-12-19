# Chapter 5: Inheritance and Polymorphism

**Inheritance** models "is-a" relationships. **Polymorphism** lets code operate on base types while derived types provide specialized behavior.

## Base and Derived Classes

```cpp
class Shape {
public:
    virtual ~Shape() = default;  // virtual destructor — critical!

    virtual double area() const = 0;  // pure virtual — abstract
    virtual void draw() const { std::println("drawing shape"); }

    void describe() const {
        std::println("area = {}", area());
    }
};

class Circle : public Shape {
    double radius_;
public:
    explicit Circle(double r) : radius_{r} {}
    double area() const override { return 3.14159 * radius_ * radius_; }
    void draw() const override { std::println("drawing circle"); }
};

class Rectangle : public Shape {
    double w_, h_;
public:
    Rectangle(double w, double h) : w_{w}, h_{h} {}
    double area() const override { return w_ * h_; }
};
```

### Access in Inheritance

| Inheritance | `public` base | `protected` base | `private` base |
|-------------|---------------|--------------------|----------------|
| `public` | public→public | protected→protected | private→inaccessible |
| `protected` | public→protected | ... | ... |
| `private` | public→private | ... | ... |

Almost always use **`public` inheritance** for "is-a".

## Dynamic Polymorphism

```cpp
void render(const Shape& shape) {
    shape.draw();  // calls Circle::draw or Rectangle::draw
}

std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(2.0));
shapes.push_back(std::make_unique<Rectangle>(3, 4));

for (const auto& s : shapes) {
    render(*s);
}
```

**Virtual functions** dispatch at **runtime** via vtable (see Object Model chapter).

## `override` and `final`

```cpp
class Base {
public:
    virtual void foo() const;
    virtual void bar() const;
};

class Derived : public Base {
public:
    void foo() const override;              // explicitly overrides
    void bar() const override final;        // no further override
    // void baz() const override;          // error — not in base
};
```

`override` catches typos at compile time. `final` stops overriding chains.

## Virtual Destructor Rule

If a class has **any virtual function**, its destructor should be **virtual** (or protected + non-public delete pattern).

```cpp
Shape* raw = new Circle{1.0};
delete raw;  // OK only because ~Shape() is virtual
// Otherwise undefined behavior — wrong destructor
```

With smart pointers:

```cpp
std::unique_ptr<Shape> p = std::make_unique<Circle>(1.0);
// ~unique_ptr calls virtual ~Shape → ~Circle correctly
```

## Slicing

```cpp
Circle c{5.0};
Shape s = c;  // SLICING — only Shape subobject copied; Circle part lost
s.area();     // wrong if area were non-virtual; disaster with polymorphism
```

Avoid copying polymorphic objects by value. Use pointers or references.

## Covariant Return Types

A derived `override` may return a **more derived** pointer type:

```cpp
class Cloneable {
public:
    virtual Cloneable* clone() const = 0;
};

class Widget : public Cloneable {
public:
    Widget* clone() const override { return new Widget{*this}; }
};
```

## `dynamic_cast` — Runtime Type Check

```cpp
Shape* p = new Circle{2.0};
if (auto* c = dynamic_cast<Circle*>(p)) {
    std::println("radius operations...");
}
```

Requires polymorphic base (virtual function). Prefer **virtual behavior** over type switches when possible.

## Composition Over Inheritance

Not every relationship is "is-a":

```cpp
// Prefer composition
class Car {
    Engine engine_;   // has-a
    Wheel wheels_[4];
};

// Inheritance when behavior truly varies by subtype
class Drawable {
    virtual void draw() const = 0;
};
```

Deep inheritance hierarchies are hard to maintain. Favor **small interfaces** and **composition**.

## Multiple Inheritance

C++ allows inheriting from multiple bases:

```cpp
class Device {};
class Printable {
public:
    virtual void print() const = 0;
};

class Scanner : public Device, public Printable {
public:
    void print() const override { /* ... */ }
};
```

**Virtual inheritance** solves diamond problem — advanced topic; use interfaces (abstract bases with no data) to keep hierarchies simple.

## Modern Alternative: `std::variant` + `std::visit`

For closed sets of types without virtual overhead:

```cpp
using ShapeVariant = std::variant<Circle, Rectangle>;

struct DrawVisitor {
    void operator()(const Circle& c) const { /* draw circle */ }
    void operator()(const Rectangle& r) const { /* draw rect */ }
};

ShapeVariant s = Circle{1.0};
std::visit(DrawVisitor{}, s);
```

Trade-off: closed set only; no runtime plugin extensibility.

## Afire Engine in Practice

Afire's component hierarchy is a real polymorphic tree. `GameComponent` defines the virtual contract; dozens of `final` subclasses (`MeshComponent`, `Rigidbody2D`, `HealthComponent`, …) override `Kind()` and selective hooks.

When the engine updates a frame, it calls through the base pointer without knowing the concrete type:

```cpp
// afire/src/afire/ecs/GameObject.cpp (simplified)
void GameObject::UpdateComponents(const FrameTiming& timing, IEngineContext& context) {
    for (std::size_t i = 0; i < components.GetSize(); ++i) {
        GameComponent* c = components[i].Get();
        if (c != nullptr) {
            c->OnUpdate(timing, *this, context);  // dynamic dispatch
        }
    }
}
```

Components are sorted by `UpdatePriority()` before the loop — animation drivers run before `AnimatorComponent` playback.

Afire also uses **virtual inheritance** in the UI layer to avoid the diamond problem:

```cpp
// IUiButton inherits virtually from IUiElement
class IUiButton : public virtual IUiElement { /* ... */ };
```

`AfireTreeView` combines interface inheritance with a concrete base:

```cpp
class AfireTreeView final : public ITreeView, public UiElementBase { /* ... */ };
```

`UiElementBase` applies the **template method** pattern: public `Measure()` calls protected virtual `DoMeasure()` — the same NVI idiom from the interfaces chapter, now in production UI code.

## Chapter Summary

- Use **public inheritance** for substitutable subtypes
- Always **virtual destructor** on polymorphic bases
- `override`/`final` document intent; avoid **slicing**
- Prefer composition; consider `variant` for closed type sets

**Next:** [Interfaces and Abstract Classes](03-interfaces-and-abstract-classes.md)
