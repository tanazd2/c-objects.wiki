# ⚙️ install.sh

## 1. Overview

### 1.1 Purpose

`install.sh` installs the Objects Tool into **Termux environment only**.

---

## 2. Behavior

### 2.1 What It Does

- Installs header → `$PREFIX/include/objects.h`  
- Installs binary → `$PREFIX/bin/objects`  
- Sets executable permissions  

---

## 3. Full Script

```sh
#!/data/data/com.termux/env

set -e

echo "[*] Installing Objects Tool (Termux Only)"

# Ensure running in Termux
if [ -z "$PREFIX" ]; then
    echo "[!] Not running in Termux"
    exit 1
fi

INCLUDE_DIR="$PREFIX/include"
BIN_DIR="$PREFIX/bin"

echo "[*] Creating directories if missing..."
mkdir -p "$INCLUDE_DIR"
mkdir -p "$BIN_DIR"

echo "[*] Installing header..."
cp objects.h "$INCLUDE_DIR/objects.h"

echo "[*] Building binary..."
clang src/main.c -o objects

echo "[*] Installing binary..."
cp objects "$BIN_DIR/objects"
chmod +x "$BIN_DIR/objects"

echo "[✓] Installation complete!"
echo "Run: objects"
```

---

## 4. Execution

### 4.1 Run Installer

```sh
chmod +x install.sh
./install.sh
```

---

## 5. Internal Steps (Detailed)

### 5.1 Environment Check

- Verifies `$PREFIX` exists  
- Prevents Linux installation  

---

### 5.2 Directory Setup

- Ensures include + bin exist  

---

### 5.3 Compilation

```sh
clang src/main.c -o objects
```

---

### 5.4 Deployment

- Header copied  
- Binary copied  
- Permissions fixed  

---

## 6. File Locations

```
$PREFIX/include/objects.h
$PREFIX/bin/objects
```

---

## 7. Uninstall

```sh
rm -f $PREFIX/include/objects.h
rm -f $PREFIX/bin/objects
```

---

## 8. Troubleshooting

### 8.1 clang not found

```sh
pkg install clang
```

---

### 8.2 Permission denied

```sh
chmod +x install.sh
```

---

## 9. Safety Notes

- No system files modified  
- No root required  
- Fully reversible  

---

## 10. Navigation

[[Home]]  
[[Objects Tool]]  
[[Examples]]