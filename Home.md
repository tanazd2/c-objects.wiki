Welcome to the c-objects wiki!
# 🧩 C Objects Wiki

Welcome to the official documentation for **C Objects**.

This project introduces a powerful concept:

```
Obj = data + behavior
.obj → C → executable
```

It includes:

- **objects.h** → Object system for C  
- **aarch64-linux-android-objects** → Tool to compile `.obj` into executables  

---

# 🚀 Quick Start (Termux)

```bash
curl -fsSL https://raw.githubusercontent.com/tanazd2/c-objects/main/install.sh | bash
```

---

# 📚 Documentation

Navigate through the wiki:

- [[objects.h]] — Core object system  
- [[Objects Tool]] — `.obj` compiler tool  
- [[Examples]] — Sample usage  
- [[Internals]] — How it works  
- [[FAQ]] — Common questions  

---

# ⚡ What is this?

C Objects lets you:

- Define objects in pure C  
- Attach data + functions  
- Execute objects like programs  
- Compile `.obj` files into real binaries  

---

# 🔥 Example

```c
#include <objects.h>

void run(Obj* o, int argc, char** argv) {
    // your logic
}

obj(myobj) {
    line("Hello");
    line("World");
    cmd(run);
}

int main() {
    objrune(myobj, "arg1");
}
```

---

# 🛠️ Tool Usage

```bash
aarch64-linux-android-objects my.obj main.c -o myprog
```

---

# 🎯 Philosophy

This project pushes C beyond traditional limits by treating:

```
Objects as executable units
```

---

# 👑 Author

Tanazd2

---

# 🔗 Next

Start here → [[objects.h]]
