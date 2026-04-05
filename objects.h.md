# 🧩 objects.h

## 1. Overview

### 1.1 Purpose

#### 1.1.1 Definition

`objects.h` is a **macro-based object system for C** that provides a DSL (domain-specific language) for defining structured data.

---

### 1.2 Core Model

#### 1.2.1 Object Definition

An object consists of:

- Raw text lines  
- Key-value pairs  
- Stored commands  

---

#### 1.2.2 Conceptual Formula

```
Object = Lines + KV + Commands
```

---

## 2. Object Structure

---

### 2.1 Internal Layout

#### 2.1.1 Lines

- Stored as:
```
char lines[MAX_OBJ_LINES][MAX_LINE_LEN]
```

---

#### 2.1.2 Key-Values

- Stored as:
```
ObjKV kvs[MAX_OBJ_KV]
```

---

#### 2.1.3 Commands

- Stored as:
```
ObjCmd cmds[MAX_OBJ_CMDS]
```

---

### 2.2 Counters

#### 2.2.1 Line Counter

```
int line_count;
```

---

#### 2.2.2 KV Counter

```
int kv_count;
```

---

#### 2.2.3 Command Counter

```
int cmd_count;
```

---

## 3. DSL Syntax

---

### 3.1 obj(name)

#### 3.1.1 Purpose

Defines a new object.

---

#### 3.1.2 Syntax

```c
obj(app) {
    // statements
}
```

---

#### 3.1.3 Behavior

- Creates `obj_app`
- Initializes counters to 0
- Executes block once using macro trick

---

#### 3.1.4 Internal Expansion

```c
Obj obj_app = { .name = "app" };

for (Obj* _o = &obj_app; _o; _o = NULL)
```

---

---

### 3.2 objadd(name)

#### 3.2.1 Purpose

Extends an existing object.

---

#### 3.2.2 Syntax

```c
objadd(app) {
    line("extra");
}
```

---

#### 3.2.3 Behavior

- Reuses existing object
- Appends data

---

---

## 4. Data Commands

---

### 4.1 line(...)

---

#### 4.1.1 Purpose

Stores raw text.

---

#### 4.1.2 Syntax

```c
line("Hello");
```

---

#### 4.1.3 Storage

```
obj.lines[]
```

---

#### 4.1.4 Behavior

- Copies string into buffer  
- Increments `line_count`  

---

#### 4.1.5 Constraints

- Max lines: fixed  
- Max length: fixed  

---

---

### 4.2 kv(key, value)

---

#### 4.2.1 Purpose

Stores key-value pairs.

---

#### 4.2.2 Syntax

```c
kv(foo, 42);
kv(bar, "hello");
```

---

#### 4.2.3 Storage

```
obj.kvs[]
```

---

#### 4.2.4 Representation

```
foo = 42
bar = hello
```

---

#### 4.2.5 Behavior

- Key stored as string (`#key`)  
- Value converted to string  

---

#### 4.2.6 Limitations

- Values are stringified  
- No type safety  

---

---

### 4.3 cmd(function, args...)

---

#### 4.3.1 Purpose

Stores commands (NOT executed automatically).

---

#### 4.3.2 Syntax

```c
cmd(printf, "Hello\n");
cmd(system, "ls");
```

---

#### 4.3.3 Storage

```
obj.cmds[]
```

---

#### 4.3.4 Representation

```
printf "Hello\n"
system "ls"
```

---

#### 4.3.5 Behavior

- Converts function + args into string  
- Stores as command entry  

---

#### 4.3.6 Execution Model

##### 4.3.6.1 Important

Commands are:

- Stored ✔  
- Not executed ❌  

---

##### 4.3.6.2 Required

User must implement:

- Parser  
- Executor  

---

---

## 5. Memory Model

---

### 5.1 Allocation

#### 5.1.1 Type

- Static only  
- No heap usage  

---

### 5.2 Lifetime

- Exists for entire program  

---

### 5.3 Safety

#### 5.3.1 Risks

- Buffer overflow (if limits exceeded)  
- No runtime checks  

---

---

## 6. Execution Model

---

### 6.1 Macro Trick

#### 6.1.1 Mechanism

```c
for (Obj* _o = &obj; _o; _o = NULL)
```

---

#### 6.1.2 Result

- Executes block exactly once  
- Provides scoped pointer  

---

---

## 7. Data Access

---

### 7.1 Lines

```c
obj.lines[i]
```

---

### 7.2 KV

```c
obj.kvs[i].key
obj.kvs[i].value
```

---

### 7.3 Commands

```c
obj.cmds[i]
```

---

---

## 8. Example

---

### 8.1 Full Object

```c
obj(app) {
    line("Start");

    kv(mode, "prod");
    kv(version, "1.0");

    cmd(printf, "Hello\n");
    cmd(system, "ls");
}
```

---

---

## 9. Use Cases

---

### 9.1 Config Systems

- Store settings  
- Read at runtime  

---

### 9.2 Embedded DSL

- Structured definitions in C  

---

### 9.3 Command Queues

- Store actions  
- Execute later  

---

---

## 10. Limitations

---

### 10.1 Structural

- Fixed-size arrays  
- No resizing  

---

### 10.2 Execution

- No built-in interpreter  

---

### 10.3 Typing

- Everything becomes string  

---

---

## 11. Future Extensions

---

### 11.1 Possible Features

- Command interpreter  
- KV lookup API  
- Dynamic allocation  
- File-based `.obj` parser  

---

---

## 12. Navigation

[[Home]]  
[[Objects Tool]]  
[[Examples]]  
[[install.sh]]