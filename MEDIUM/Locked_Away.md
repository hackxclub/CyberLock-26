# Challenge: Locked Away

## Challenge Summary

| Field | Value |
|-------|-------|
| **Binary name** | `lost_key.exe` |
| **Goal** | Recover the hidden flag |
| **Flag format** | `CTF{*****}` |
| **Category** | Reverse Engineering |
| **Difficulty** | Medium |

---

## Challenge Description
You are given a compiled binary that claims to have lost the key required to decrypt an encrypted flag. The program displays a hex-encoded string and asks the user to provide a key. Supposedly, if the correct key is entered, the flag will be revealed.

However, the binary offers no direct hints about the key, and brute-forcing appears impractical. The challenge requires reverse engineering the program logic to uncover how the key is constructed and how the decryption works.

## Initial Reconnaissance

The candidate executes the binary and observes the following behavior:

- The program prints an encrypted hex string.
- It prompts the user to enter a key.
- Regardless of input, the program attempts to decrypt the message.

This suggests that the real logic may be hidden internally rather than relying purely on user input.

## Step 1: Static Analysis
The candidate loads the binary into **Ghidra** for static analysis. During function inspection, several non-descriptive functions (e.g., `FUN0010230`) are identified. One of these functions returns a string that is later used during the decryption routine.



## Step 2: Identifying Key Construction

Further analysis reveals that the key is not stored directly as a string. Instead, it is constructed dynamically using multiple helper functions:

- **Individual characters are generated using:**
  - Arithmetic operations
  - Bitwise XOR
  - Loops and offsets
- The key is assembled in parts across different functions and concatenated later.

By analyzing these functions, the candidate reconstructs the key as: `locked_up`

## Step 3: Understanding the Encryption Logic

The encrypted flag is stored as a hex string in the binary. The decryption process follows these steps:

1. Convert each pair of hex characters into a byte.
2. **XOR** each byte with a repeating key.
3. Append the result to the output string.

This confirms that the encryption used is a **repeating-key XOR cipher**.



## Step 4: Recovering the Flag
Using the recovered key (`locked_up`) and applying XOR decryption to the hex string, the candidate successfully decrypts the message.

## Step 5: Capture the Flag
**Flag obtained:** `CTF{T#3_K3Y_T0_R3V3RS@L}`

---

## Explanation of the Vulnerability

The binary file relies on **security through obscurity**:

- **Obfuscation:** The key is hidden through obfuscation rather than removed.
- **Lack of Validation:** No real validation prevents extraction of the key through reverse engineering.
- **Weak Encryption:** XOR encryption provides no security once the key is known.

## Skills Tested

- Static binary analysis
- Reverse engineering with Ghidra
- XOR encryption/decryption
- Recognizing obfuscation techniques
- Understanding compiled C++ logic

## Key Learning Points

- **Obfuscation does not equal security:** Complexity is not a replacement for true cryptographic protection.
- **XOR Vulnerability:** XOR encryption is weak when the key is reused or discoverable.
- **Analysis Potential:** Reverse engineering can reveal hidden secrets even when source code is unavailable.
- **Obfuscation Limits:** Splitting sensitive values across functions only slows, but does not stop, determined analysis.
