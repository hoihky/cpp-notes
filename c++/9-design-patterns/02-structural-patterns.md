---
title: Structural Patterns
order: 2
---

# Chapter: Structural Patterns

**Structural patterns** compose objects and classes into larger structures — adapters, decorators, facades.

## Adapter

Convert one interface to another:

```cpp
class LegacyPrinter {
public:
    void print_old(const char* text) { std::puts(text); }
};

class IPrinter {
public:
    virtual void print(std::string_view s) = 0;
    virtual ~IPrinter() = default;
};

class PrinterAdapter : public IPrinter {
    LegacyPrinter& legacy_;
public:
    explicit PrinterAdapter(LegacyPrinter& l) : legacy_{l} {}
    void print(std::string_view s) override {
        legacy_.print_old(std::string{s}.c_str());
    }
};
```

**Object adapter** (composition) preferred over multiple inheritance.

## Decorator

Add behavior dynamically without subclass explosion:

```cpp
class Stream {
public:
    virtual void write(std::string_view data) = 0;
    virtual ~Stream() = default;
};

class FileStream : public Stream {
    std::FILE* f_;
public:
    void write(std::string_view data) override {
        std::fwrite(data.data(), 1, data.size(), f_);
    }
};

class BufferedStream : public Stream {
    Stream& inner_;
    std::vector<char> buf_;
public:
    explicit BufferedStream(Stream& inner) : inner_{inner} {}
    void write(std::string_view data) override {
        buf_.insert(buf_.end(), data.begin(), data.end());
        if (buf_.size() >= 4096) flush();
    }
    void flush() {
        inner_.write({buf_.data(), buf_.size()});
        buf_.clear();
    }
};
```

Stack decorators: `BufferedStream{EncryptedStream{FileStream{...}}}`.

## Facade

Simplified API over complex subsystem:

```cpp
class CodecFacade {
    Encoder enc_;
    Compressor comp_;
public:
    std::vector<std::byte> encode_and_compress(std::span<const std::byte> raw) {
        auto encoded = enc_.encode(raw);
        return comp_.compress(encoded);
    }
};
```

## Composite

Tree of part-whole hierarchies:

```cpp
class Component {
public:
    virtual void render() const = 0;
    virtual ~Component() = default;
};

class Leaf : public Component {
    std::string text_;
public:
    void render() const override { std::println("{}", text_); }
};

class Composite : public Component {
    std::vector<std::unique_ptr<Component>> children_;
public:
    void add(std::unique_ptr<Component> c) {
        children_.push_back(std::move(c));
    }
    void render() const override {
        for (const auto& c : children_) c->render();
    }
};
```

## Bridge

Separate abstraction from implementation:

```cpp
class RenderImpl {
public:
    virtual void draw_circle(float x, float y, float r) = 0;
    virtual ~RenderImpl() = default;
};

class OpenGLRender : public RenderImpl { /* ... */ };
class VulkanRender : public RenderImpl { /* ... */ };

class Shape {
protected:
    RenderImpl& renderer_;
public:
    explicit Shape(RenderImpl& r) : renderer_{r} {}
    virtual void draw() = 0;
};
```

## Pimpl Idiom (Compilation Firewall)

```cpp
// widget.hpp
class Widget {
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
public:
    Widget();
    ~Widget();
    void do_work();
};

// widget.cpp
struct Widget::Impl { /* heavy includes */ };
Widget::Widget() : pimpl_{std::make_unique<Impl>()} {}
Widget::~Widget() = default;
```

Reduces compile dependencies — common in libraries.

## Chapter Summary

- **Adapter** — legacy interop
- **Decorator** — stack behaviors on streams/UI
- **Facade** — simple entry point
- **Composite** — tree structures
- **Pimpl** — hide implementation details

**Next:** [Behavioral Patterns](03-behavioral-patterns.html)
