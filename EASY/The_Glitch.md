# ⚡ The Glitch

> *"Did you see that?!"*

## Category
**Timing Attack / Script Analysis**

## Difficulty
**Easy**

## Description

We've recovered a corrupted data purge program from a compromised server. During our initial analysis, one of our interns swore they saw something flash on the screen... but nobody believed them.

**"There was something there! Just for a split second!"**

Maybe it was nothing. Maybe it was everything.

## Instructions

1. Download and run `challenge.py` in your terminal
2. Watch the "System Purge" animation carefully
3. Find the hidden flag

## Files

- [challenge.py](challenge.py) - The corrupted purge program

## Hints

<details>
<summary>💡 Hint 1 (Click to reveal)</summary>
The flag appears on screen... but blink and you'll miss it.
</details>

<details>
<summary>💡 Hint 2 (Click to reveal)</summary>
What if you could slow down time? Check the source code...
</details>

<details>
<summary>💡 Hint 3 (Click to reveal)</summary>
Look for `time.sleep()` - what happens if you change the duration?
</details>

## Flag Format

`CTF{...}`

---

*Sometimes the truth is hidden in plain sight... for 0.02 seconds.*
