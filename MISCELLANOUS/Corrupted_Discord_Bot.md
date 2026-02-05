# 🎮 The "Corrupted" Discord Bot

## 📋 Challenge Information

| Field | Value |
|-------|-------|
| **Difficulty** | MEDIUM |
| **Category** | MISC / Steganography / Polyglot |
| **Points** | 300-400 (suggested) |
| **Flag** | `CTF{n0th1ng_1s_wh4t_1t_s33ms}` |

---

## 📖 Scenario

> *"My friend leaked this Discord bot token. He said the bot invites you to a secret server with a flag, but the token looks... weird. Can you figure out what's going on?"*

Provide players with: `leaked_token.txt`

---

## 🎯 The Polyglot

The file contains **multiple layers**:

### Layer 1: Discord Bot Token (Fake)
```
MTAwMTAwMTEwMTAw.WHRaMlpR.ZSoqJjGIyFUTGhVFIRUaRiZE
```
Looks like a valid Discord token (3 parts separated by dots).

### Layer 2: Base64 → Binary
Decode the third part (`ZSoqJjGIyFUTGhVFIRUaRiZE`) from Base64:
```
01100101 00101010 00101010 00100110 00110001 10001000 ...
```

### Layer 3: Binary → Morse Code
Convert binary using: `01 = .`, `10 = -`, `00 = letter space`, `11 = word space`
```
.-.. --- --- -.- / .- - / - .... . / .-- .... .. - . ... .--. .- -.-. .
```

### Layer 4: Morse → Text
```
LOOK AT THE WHITESPACE
```

### Layer 5: Whitespace Programming Language!
The file contains **hidden whitespace characters** (spaces, tabs, newlines) that form a valid Whitespace program.

Run through a Whitespace interpreter → **Prints the flag!**

---

## 🔍 Solution Walkthrough

### Step 1: Failed Token Usage
Player tries to use the token with Discord API → Fails (invalid token).

### Step 2: Recognize Base64
The token looks like Base64. Decode the third part:
```bash
echo "ZSoqJjGIyFUTGhVFIRUaRiZE" | base64 -d | xxd
```
Output looks like binary data.

### Step 3: Binary Analysis
Convert bytes to binary string, notice patterns of 01, 10, 00, 11.

### Step 4: Morse Decode
Recognize Morse code encoding:
- `01` = dot (.)
- `10` = dash (-)
- `00` = letter separator
- `11` = word separator

Decode: `LOOK AT THE WHITESPACE`

### Step 5: Whitespace Language
Go back to the original file. Open in hex editor or use:
```bash
cat -A leaked_token.txt
```
Notice hidden spaces and tabs between visible characters.

### Step 6: Run Whitespace
Use an online interpreter:
- https://www.dcode.fr/whitespace-language
- https://tio.run/#whitespace

Copy the ENTIRE file content (including invisible chars) → Run → Flag appears!

---

## 🛠️ Tools for Solving

1. **Base64 Decoder**: CyberChef, command line
2. **Binary to Text**: CyberChef, Python
3. **Morse Code Decoder**: dcode.fr, morsecode.world
4. **Whitespace Interpreter**: dcode.fr, TIO.run
5. **Hex Editor**: HxD, xxd (to see hidden whitespace)

---

## 📚 Learning Objectives

1. **Multi-layer encoding** - Recognizing nested encodings
2. **Esoteric languages** - Whitespace programming
3. **Steganography** - Hidden data in plain sight
4. **Polyglot files** - Files that work as multiple things

---

## 🗂️ Files

```
MISC/corrupted-discord-bot/
├── leaked_token.txt    # The challenge file (give to players)
├── generate.py         # Generator script (keep secret)
└── README.md           # This file
```

---

## ✅ Verification

Run the token file through a Whitespace interpreter:
```
Output: CTF{n0th1ng_1s_wh4t_1t_s33ms}
```

---

## 🏷️ Tags

`misc` `steganography` `encoding` `whitespace` `esoteric` `polyglot`
