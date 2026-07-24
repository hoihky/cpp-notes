---
title: Creational Patterns
order: 1
---

# Chapter: Creational Patterns

**Creational patterns** control how objects are instantiated — hiding construction complexity and enforcing single instances or families of related objects.

## Singleton (Use Sparingly)

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst;  // C++11 thread-safe once
        return inst;
    }

    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;

    std::string db_url() const { return db_url_; }

private:
    Config() = default;
    std::string db_url_{"localhost"};
};
```

**Modern preference:** dependency injection over global singletons. If needed, **Meyers singleton** (function-local static) is thread-safe.

## Factory Method

```cpp
class Document {
public:
    virtual ~Document() = default;
    virtual void save() const = 0;
};

class PdfDocument : public Document {
public:
    void save() const override { /* PDF */ }
};

class HtmlDocument : public Document {
public:
    void save() const override { /* HTML */ }
};

class Application {
public:
    virtual std::unique_ptr<Document> create_document() = 0;
};

class PdfApp : public Application {
public:
    std::unique_ptr<Document> create_document() override {
        return std::make_unique<PdfDocument>();
    }
};
```

Virtual factory in derived apps — open/closed principle.

## Abstract Factory

Family of related products:

```cpp
struct Button { virtual void draw() = 0; virtual ~Button() = default; };
struct Checkbox { virtual void draw() = 0; virtual ~Checkbox() = default; };

struct WinButton : Button { void draw() override { /* Win */ } };
struct WinCheckbox : Checkbox { void draw() override { /* Win */ } };

struct MacButton : Button { void draw() override { /* Mac */ } };
struct MacCheckbox : Checkbox { void draw() override { /* Mac */ } };

struct GUIFactory {
    virtual std::unique_ptr<Button> make_button() = 0;
    virtual std::unique_ptr<Checkbox> make_checkbox() = 0;
    virtual ~GUIFactory() = default;
};
```

## Builder

Step-by-step construction of complex objects:

```cpp
class Pizza {
    friend class PizzaBuilder;
    std::vector<std::string> toppings_;
    bool cheese_{true};
public:
    void describe() const;
};

class PizzaBuilder {
    Pizza pizza_;
public:
    PizzaBuilder& add(std::string topping) {
        pizza_.toppings_.push_back(std::move(topping));
        return *this;
    }
    PizzaBuilder& no_cheese() { pizza_.cheese_ = false; return *this; }
    Pizza build() { return std::move(pizza_); }
};

auto p = PizzaBuilder{}.add("pepperoni").add("mushroom").build();
```

C++ also uses **named parameters** via fluent builders or `std::optional` fields.

## Prototype

Clone via virtual `clone()`:

```cpp
class Shape {
public:
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double r_;
public:
    std::unique_ptr<Shape> clone() const override {
        return std::make_unique<Circle>(*this);
    }
};
```

## Modern: `make_unique` / `make_shared`

Factory functions returning smart pointers — standard creational idiom:

```cpp
std::unique_ptr<Widget> create_widget(WidgetConfig cfg) {
    return std::make_unique<Widget>(std::move(cfg));
}
```

## Chapter Summary

- **Singleton** — rare; prefer DI; Meyers static if needed
- **Factory method** — virtual creation in derived classes
- **Abstract factory** — families of products
- **Builder** — fluent multi-step construction
- Use **`make_unique`** in factory functions

**Next:** [Structural Patterns](02-structural-patterns.html)
