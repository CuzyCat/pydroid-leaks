# Pydroid Leaks

**Premium & Custom-Built Python Wheels for Pydroid 3**

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/CuzyCat/pydroid-leaks) [![Download](https://img.shields.io/badge/Download-Releases-0078D4?style=for-the-badge&logo=github)](https://github.com/CuzyCat/pydroid-leaks/releases) [![Pydroid 3](https://img.shields.io/badge/Pydroid_3-Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=ru.iiec.pydroid3) [![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)

---

## About

**Pydroid Leaks** provides a collection of premium and custom-built Python wheels (`.whl`) intended for the Pydroid 3 Python environment on Android.

The collection includes packages and native libraries for scientific computing, machine learning, computer vision, and other Python applications.

### Available Packages

- TensorFlow
- OpenCV
- PyTorch
- Other scientific computing and machine learning packages.

## Download

1. Visit the [Releases](https://github.com/CuzyCat/pydroid-leaks/releases) page.
2. Select the desired release.
3. Download the provided `.zip` package.
4. Extract it using [ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver) or another compatible extraction utility.
5. Locate the Python wheels inside the extracted directory.

## Installation

### 1. Check Compatibility

Open the **Pydroid 3 terminal** and check your Python version:

```bash
python --version
```

Check your device architecture:

```bash
python -c "import platform; print(platform.machine())"
```

Make sure the selected wheel matches your Python version, ABI, and device architecture.

### 2. Install the Wheel

Use pip through the Pydroid 3 terminal:

```bash
pip install "PATH_TO_FOLDER/decoded_wheel/{wheel_name}/{wheel_name}.whl"
```

Replace the path with the actual location of your extracted wheel.

> [!WARNING]
> **Never rename the wheel files.** Pydroid requires the original filename, and changing it may prevent `pip` from installing the `.whl` file.

### 3. Verify Installation

Check whether the package was installed successfully:

```bash
python -m pip show PACKAGE_NAME
```

You can also test the installation by importing the package in your Python environment.

Some packages may require additional dependencies or native libraries.

## Understanding the Wheel Protection

**When you try to extract all the files inside the Pydroid repository plugin, all of the premium** **`.whl`** **files are encrypted.** 

The original wheel files were protected using a **repeating-key XOR transformation**, which operates on the file byte by byte and applies the same 48-byte key repeatedly.

### 1. Key

The key was found hardcoded inside the application after several attempts at reverse engineering:

```python
KEY = b"CongratulationsOnBreakingThisAwesomeCryptosystem"
key_len = len(KEY)  # 48 bytes
```

Because the key contains ASCII characters, its 48 characters correspond to 48 bytes.

### 2. XOR Fundamentals

XOR (exclusive OR) compares two bits and returns `1` when they differ, or `0` when they are equal.

| A | B | A XOR B |
|---|---|---------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The key property used by the decoder is:

`(A XOR B) XOR B = A`

Applying the same key twice restores the original byte. Therefore, the same XOR operation can reverse the transformation.

### 3. Decoding Formula

Let:

- `C_i` = protected input byte at absolute file position `i`
- `P_i` = decoded output byte at absolute file position `i`
- `K_j` = key byte at index `j`
- `m` = key length (48 bytes)
- `XOR` = bitwise exclusive OR

The protection transformation can be represented as:

```text
C_i = P_i XOR K[i mod m]
```

The decoder reverses it using:

```text
P_i = C_i XOR K[i mod 48]
```

The modulo operation keeps the key index within the key's length. For example:

```text
48 mod 48 = 0
```

When the file position reaches byte 48, the key index wraps around to the first key byte.

### 4. Chunk Processing and Key Continuity

The script reads each file in chunks of 8,192 bytes instead of loading the entire file into memory. The key position must remain continuous across these chunks.

For a chunk beginning at absolute file offset `s`, the key index for byte `j` within that chunk is:

```text
(s + j) mod 48
```

```python
pos = 0

while True:
    chunk = fin.read(8192)
    if not chunk:
        break

    decoded = bytearray(chunk)
    for i in range(len(decoded)):
        decoded[i] ^= KEY[(pos + i) % key_len]

    fout.write(decoded)
    pos += len(chunk)
```

`pos` tracks the number of bytes processed so far. Resetting it to zero for every chunk would restart the key at the wrong position and produce incorrect output.

## Important Notice

- Compatibility is not guaranteed across all Android devices or Pydroid versions.
- Some packages require specific Python versions, ABIs, architectures, or native dependencies.
- Package names, trademarks, and intellectual property remain the property of their respective owners.
- This project is not affiliated with or endorsed by Pydroid 3, Google, TensorFlow, OpenCV, PyTorch, or their respective developers.
- Each package remains subject to its applicable licensing and redistribution conditions. 

> [!NOTE]
> **All wheel files distributed in this repository have already been decoded. No additional decoding is required before installation.**


No blanket license is provided for third-party binaries distributed through this project.

Each package remains subject to its respective license and redistribution conditions.

---
