# 🧪 Examples (Full Showcase)

## 1. Overview

### 1.1 Purpose

This page demonstrates **real-world usage patterns**, from basic to advanced.

---

## 2. Ultra Basic

### 2.1 Single Line Object

```c
#include <stdio.h>
#include "objects.h"

obj(hello) {
    line("Hello Objects!");
}

int main() {
    printf("%s\n", obj_hello.lines[0]);
}
```

---

## 3. Printing All Lines

### 3.1 Loop Through Lines

```c
obj(text) {
    line("Line 1");
    line("Line 2");
    line("Line 3");
}

int main() {
    for (int i = 0; i < obj_text.line_count; i++) {
        printf("%s\n", obj_text.lines[i]);
    }
}
```

---

## 4. Key-Value Database

### 4.1 Config Object

```c
obj(config) {
    kvs("username", "yohan");
    kvs("theme", "dark");
    kvs("mode", "debug");
}
```

---

### 4.2 Lookup Function

```c
char* get(Obj* o, const char* key) {
    for (int i = 0; i < o->kv_count; i++) {
        if (strcmp(o->kvs[i].key, key) == 0) {
            return o->kvs[i].value;
        }
    }
    return NULL;
}
```

---

### 4.3 Usage

```c
printf("%s\n", get(&obj_config, "theme"));
```

---

## 5. Command Execution

### 5.1 Simple Runner

```c
void run(Obj* o, int argc, char** argv) {
    printf("Running: %s\n", o->name);
}

obj(app) {
    cmd(run);
}

int main() {
    objrune(app);
}
```

---

## 6. Argument Handling

### 6.1 CLI Style

```c
void run(Obj* o, int argc, char** argv) {
    for (int i = 0; i < argc; i++) {
        printf("Arg[%d]: %s\n", i, argv[i]);
    }
}

obj(cli) {
    cmd(run);
}

int main() {
    objrune(cli, "build", "run", "test");
}
```

---

## 7. Object Extension System

### 7.1 Modular Design

```c
obj(base) {
    line("Base Loaded");
}

objadd(base) {
    kvs("version", "1.0");
}

objadd(base) {
    kvs("status", "stable");
}
```

---

## 8. Multi-Object System

### 8.1 Example

```c
obj(user) {
    kvs("name", "Yohan");
}

obj(system) {
    kvs("os", "Termux");
}
```

---

### 8.2 Usage

```c
printf("%s\n", obj_user.kvs[0].value);
printf("%s\n", obj_system.kvs[0].value);
```

---

## 9. Full Application Example

### 9.1 App Object

```c
#include <stdio.h>
#include "objects.h"

void run(Obj* o, int argc, char** argv) {
    printf("App: %s\n", o->name);

    for (int i = 0; i < o->line_count; i++) {
        printf("Line: %s\n", o->lines[i]);
    }

    for (int i = 0; i < o->kv_count; i++) {
        printf("%s = %s\n",
            o->kvs[i].key,
            o->kvs[i].value);
    }
}

obj(app) {
    line("Start");
    kvs("env", "prod");
    cmd(run);
}

int main() {
    objrune(app, "launch");
}
```

---

## 10. Mini Config Engine

### 10.1 Define Config

```c
obj(cfg) {
    kvs("host", "localhost");
    kvs("port", "8080");
}
```

---

### 10.2 Use It

```c
printf("Connecting to %s:%s\n",
    obj_cfg.kvs[0].value,
    obj_cfg.kvs[1].value);
```

---

## 11. Safe KV Access

### 11.1 Bounds Check

```c
if (obj_cfg.kv_count > 0) {
    printf("%s\n", obj_cfg.kvs[0].value);
}
```

---

## 12. Edge Cases

---

### 12.1 Empty Object

```c
obj(empty) {}
```

---

### 12.2 No cmd()

```c
obj(noexec) {
    line("No command attached");
}
```

---

### 12.3 Overflow Risk

```c
// BAD: too many kvs
// kv_count limit exceeded → undefined behavior
```

---

## 13. Performance Pattern

### 13.1 Cache KV Index

```c
int idx = -1;

for (int i = 0; i < obj_config.kv_count; i++) {
    if (strcmp(obj_config.kvs[i].key, "mode") == 0) {
        idx = i;
        break;
    }
}
```

---

## 14. Debug Pattern

### 14.1 Print Everything

```c
void debug(Obj* o) {
    printf("== %s ==\n", o->name);

    for (int i = 0; i < o->line_count; i++)
        printf("L[%d]: %s\n", i, o->lines[i]);

    for (int i = 0; i < o->kv_count; i++)
        printf("KV[%d]: %s=%s\n",
            i,
            o->kvs[i].key,
            o->kvs[i].value);
}
```

---

## 15. Build & Run

```sh
clang example.c -o example
./example
```

---

## 16. Patterns Summary

### 16.1 Use Cases

- Config systems  
- Mini CLI tools  
- Embedded scripting  
- Static data containers  

---

## 17. Navigation

[[Home]]  
[[Objects Tool]]  
[[install.sh]]