# The Dyslexic Python - HARDCORE EDITION

## Overview
A Python bytecode obfuscation challenge with multiple layers of protection designed to be AI-proof.

**Category:** Reverse Engineering  
**Difficulty:** Medium  
**Flag:** `CTF{byt3c0d3_m4st3r_0f_0pc0d3s}`

---

## Anti-AI Features

| Layer | Technique | Why AI Fails |
|-------|-----------|--------------|
| 1 | 4 opcode swap pairs | Can't interpret binary |
| 2 | XOR string mangling | Strings tool useless |
| 3 | 3 decoy flags | AI picks wrong one |
| 4 | Anti-debug checks | Returns decoy under analysis |
| 5 | Control flow inversion | Logic is inverted |

---

## Directory Structure

```
dyslexic-python/
├── README.md              # This file
├── challenge/             # ⬅️ DISTRIBUTE THIS
│   ├── CHALLENGE.md
│   └── game.pyc
├── source/                # 🔒 KEEP SECRET
│   ├── game.py
│   └── create_challenge.py
└── solution/              # 🔒 KEEP SECRET
    ├── solve.py
    └── SOLUTION.md
```

---

## Setup

### Generate Challenge File (REQUIRES Python 3.10!)

```bash
cd source/
python3.10 create_challenge.py
```

### Verify It Works
```bash
# These should FAIL
uncompyle6 challenge/game.pyc
pycdc challenge/game.pyc

# Solution should work
python solution/solve.py challenge/game.pyc fixed.pyc
pycdc fixed.pyc
```

---

## Distribute

**ONLY:**
- `challenge/game.pyc`
- `challenge/CHALLENGE.md`

**NEVER:**
- `source/*`
- `solution/*`
- `README.md`
