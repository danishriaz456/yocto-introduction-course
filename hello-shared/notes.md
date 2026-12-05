# AArch64 Cross-Compilation & Dynamic Linking Notes

## 1. Toolchain & Environment
- **Host System:** Ubuntu 22.04 LTS (`jammy`) on `x86_64`
- **Cross-Compiler Prefix (`CROSS_COMPILE`):** `aarch64-linux-`
- **Compiler Version:** `aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0`
- **User-Space Emulator:** `qemu-aarch64-static` (`qemu-aarch64 version 6.2.0`)

---

## 2. Build Command & Output
The project uses a `Makefile` supporting `CROSS_COMPILE`, `-fPIC` shared library compilation, automatic header dependency tracking (`-MMD -MP`), and embedded `$ORIGIN` runtime library search paths.

```bash
export CROSS_COMPILE=aarch64-linux-
make clean && make
```

**Executed Build Steps:**
```text
rm -f hello libmessage.so message.o main.o message.d main.d
aarch64-linux-gcc -Wall -Wextra -O2 -MMD -MP -c main.c -o main.o
aarch64-linux-gcc -Wall -Wextra -O2 -MMD -MP -fPIC -c message.c -o message.o
aarch64-linux-gcc -shared message.o -o libmessage.so
aarch64-linux-gcc main.o -L. -lmessage -Wl,-rpath,'$ORIGIN' -o hello
```

---

## 3. Artifact Architecture Verification (`file`)
Running `file` on both generated artifacts confirms they are 64-bit little-endian ELF binaries targeting **ARM aarch64**:

```text
$ file hello
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped

$ file libmessage.so
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

---

## 4. Dynamic Linkage & Symbol Verification (`readelf`)
To verify dynamic linkage, run `aarch64-linux-readelf` (or `readelf`) on `hello` and `libmessage.so` to inspect the dynamic section (`-d`) and dynamic symbol table (`--dyn-syms`):

```bash
aarch64-linux-readelf -d hello | grep -E 'NEEDED|RUNPATH|RPATH'
aarch64-linux-readelf --dyn-syms hello
aarch64-linux-readelf --dyn-syms libmessage.so
```

**Expected Verification Details:**
- **Shared Library Dependencies (`NEEDED`):** `hello` lists `Shared library: [libmessage.so]` and `Shared library: [libc.so.6]` in its `.dynamic` section, proving `libmessage.so` is dynamically linked rather than statically compiled into the executable.
- **Runtime Search Path (`RUNPATH` / `RPATH`):** `hello` contains `Library runpath: [$ORIGIN]`, instructing the dynamic linker to search the executable's own directory for `libmessage.so` at runtime.
- **Dynamic Symbols (`--dyn-syms`):** The message function appears as an undefined (`UND`) external symbol in `hello` and as an exported global (`GLOBAL DEFAULT`) symbol in `libmessage.so`.

---

## 5. Runtime Loader Choice & Problems Solved

### Runtime Loader & Execution
- **Program Interpreter:** `/lib/ld-linux-aarch64.so.1` (embedded in `hello`).
- **Execution Choice:** Because `hello` is dynamically linked for AArch64 on an `x86_64` host, it is executed using `qemu-aarch64-static` paired with either multiarch `arm64` runtime libraries (`libc6:arm64`) or the Buildroot toolchain sysroot (`-L <sysroot>`):
  ```bash
  qemu-aarch64-static ./hello
  # Or using the toolchain sysroot directly:
  # qemu-aarch64-static -L $(aarch64-linux-gcc -print-sysroot) ./hello
  ```

### Problems Solved During Setup
1. **Missing AArch64 Dynamic Linker (`/lib/ld-linux-aarch64.so.1`):**
   - *Symptom:* `qemu-aarch64-static: Could not open '/lib/ld-linux-aarch64.so.1': No such file or directory`.
   - *Resolution:* Added `arm64` foreign architecture (`sudo dpkg --add-architecture arm64`) and installed `libc6:arm64` (or pointed QEMU to the Buildroot sysroot via `-L` as `qemu-aarch64-static -L /usr/aarch64-linux-gnu ./hello`).
