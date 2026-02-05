# Challenge: Targeted Password Cracking

**Type of Question:** OSINT (Open Source Intelligence) & Cryptography  
**Target:** Marie Selenosia (`marieselenosia150685@gmail.com`)  
**Target MD5 Hash:** `69b5bac9f08d1efbdd550885fd91d7da`

---

## Description
Marie Selenosia, the owner of *L'Atelier de Fleurs* in Pondicherry, has been locked out of her GitHub repository. After a "system scare," she found her password manager partially corrupted. 

She recovered a single MD5 hash and remembers that her password was a combination of her **pet's name**, **birth year**, and a **special character**, totaling more than 8 characters.

---

## How to Solve the Question

### Step 1: Information Gathering

Analyze the provided text files and social media persona to extract key variables:

- **Pet Name:** Poppy
- **Birth Year:** 1985
- **Special Character Hint:** The README mentioned "sandwiching" data between symbols.

### Step 2: Pattern Hypothesis

Based on the "sandwich" hint, we assume special characters are at the start and end of the string.

**Possible permutations:**
- `#Poppy1985#`
- `#1985Poppy#`
- `!Poppy1985!`
- `*1985Poppy*`

### Step 3: Cryptographic Verification
Using a tool like **Hashcat**, **John the Ripper**, or a Python script, test the hypothesized strings against the target hash.

**Python Script Verification:**

```python
import hashlib

# Testing the "Sandwich" hypothesis
target_hash = "69b5bac9f08d1efbdd550885fd91d7da"
guess = "!1985Poppy!"

if hashlib.md5(guess.encode()).hexdigest() == target_hash:
    print(f"Match found! The password is: {guess}")
```