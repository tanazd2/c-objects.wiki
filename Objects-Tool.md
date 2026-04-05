# 🛠️ Objects Tool

## 1. Overview

### 1.1 What is Objects Tool?

The **Objects Tool** is a lightweight runtime built on top of `objects.h` that allows you to:

- Define objects in C using a macro DSL  
- Attach commands to objects  
- Execute them like mini programs  

---

### 1.2 Design Philosophy

#### 1.2.1 Core Principles

- Zero dependencies  
- Fully static (no malloc)  
- Works inside Termux  
- Fast compilation with GCC/Clang  

---

## 2. Installation (Termux ONLY)

### 2.1 Requirements

#### 2.1.1 Packages

```sh
pkg update
pkg install clang make git
```

---

### 2.2 Clone Repository

```sh
git clone https://github.com/YOUR_USERNAME/objects-tool.git
cd objects-tool
```

---

### 2.3 Install

```sh
chmod +x install.sh
./install.sh
```

---

### 2.4 What install.sh Does

#### 2.4.1 Steps

- Copies `objects.h` → `$PREFIX/include/`  
- Copies binary → `$PREFIX/bin/`  
- Sets executable permissions  

---

## 3. File Structure

```
objects-tool/
├── objects.h
├── install.sh
├── examples/
│   └── hello.c
├── src/
│   └── main.c
```

---

## 4. Writing Your First Object

---

### 4.1 Minimal Example

```c
#include <stdio.h>
#include "objects.h"

void run(Obj* o, int argc, char** argv) {
    printf("Running object: %s\n", o->name);
}

obj(test) {
    line("Hello World");
    kvs("author", "Yohan");
    cmd(run);
}

int main() {
    objrune(test, "arg1", "arg2");
}
```

---

### 4.2 Compile

```sh
clang test.c -o test
```

---

### 4.3 Run

```sh
./test
```

---

## 5. CLI Tool (Optional Runtime)

---

### 5.1 objects Command

If installed globally:

```sh
objects run test
```

---

### 5.2 Internal Behavior

#### 5.2.1 Steps

1. Loads compiled object  
2. Resolves symbol  
3. Calls `run()`  

---

## 6. Commands Reference

---

### 6.1 obj()

#### 6.1.1 Purpose

Defines a new object.

---

### 6.2 objadd()

#### 6.2.1 Purpose

Extends an existing object.

---

### 6.3 line()

#### 6.3.1 Purpose

Adds a string line.

---

### 6.4 kvs()

#### 6.4.1 Purpose

Stores key-value pair.

---

### 6.5 cmd()

#### 6.5.1 Purpose

Assigns execution function.

---

### 6.6 objrune()

#### 6.6.1 Purpose

Runs object with arguments.

---

### 6.7 objrunve()

#### 6.7.1 Purpose

Runs object using argv.

---

## 7. Advanced Usage

---

### 7.1 Multiple Objects

```c
obj(a) { line("A"); }
obj(b) { line("B"); }
```

---

### 7.2 Object Extension

```c
objadd(a) {
    kvs("extra", "data");
}
```

---

### 7.3 Argument Handling

```c
void run(Obj* o, int argc, char** argv) {
    for(int i = 0; i < argc; i++) {
        printf("%s\n", argv[i]);
    }
}
```

---

## 8. Integration with Termux

---

### 8.1 Install Path

```
$PREFIX/include/objects.h
$PREFIX/bin/objects
```

---

### 8.2 Verify Installation

```sh
which objects
```

---

## 9. Debugging

---

### 9.1 Common Errors

#### 9.1.1 Undefined Reference

- Forgot to include `objects.h`

---

#### 9.1.2 Segmentation Fault

- Accessing invalid index  
- Null function pointer  

---

### 9.2 Debug Build

```sh
clang -g test.c -o test
```

---

## 10. Limitations

---

### 10.1 Fixed Sizes

- Lines capped  
- KV pairs capped  

---

### 10.2 No Dynamic Loading

- All objects compiled in  

---

## 11. Performance

---

### 11.1 Characteristics

- O(1) object access  
- O(n) KV lookup  

---

## 12. Security Notes

---

### 12.1 Risks

- Buffer overflow (if misused)  
- No bounds enforcement  

---

## 13. Example Programs

---

### 13.1 Hello World

```c
obj(hello) {
    line("Hello from Objects Tool");
}
```

---

### 13.2 Key-Value Demo

```c
obj(config) {
    kvs("mode", "debug");
}
```

---

## 14. Development Workflow

---

### 14.1 Steps

1. Write `.c` file  
2. Include `objects.h`  
3. Compile  
4. Run  

---

## 15. Contributing

---

### 15.1 Rules

- Keep it dependency-free  
- Maintain Termux compatibility  
- Avoid malloc  

---

## 16. License

### 16.1 Suggested

- MIT License  

---

## 17. Navigation

[[Home]]  
[[objects.h]]