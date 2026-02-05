# 📝 Write-up: The Zero-Nonce Protocol

## 🕵️ Analysis

AI agents often fail here because they will try to "crack" the AES key or suggest there is no vulnerability since AES-256 is strong.

A human expert looks at the `nonce = session_id.to_bytes(12, 'big')` line. This means for a single session, every encryption uses the **exact same nonce**. In AES-GCM, this is the "Forbidden Attack."

## 🛠️ The Solution (Pure Logic)

1. **XOR Cancellation:**
   Since $C1 = P1 \oplus K$ and $C2 = P2 \oplus K$, then $C1 \oplus C2 = P1 \oplus P2$.
   Therefore, $P2 = C1 \oplus C2 \oplus P1$.

2. **The Script:**

```python
def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

with open("system_config.enc", "rb") as f: c1 = f.read()
with open("flag_backup.enc", "rb") as f: c2 = f.read()

# Known plaintext from the robots.txt hint
p1 = b"User-agent: *\nDisallow: /admin\nDisallow: /config"

# Recover flag
keystream = xor(c1, p1)
flag = xor(c2, keystream)
print(flag)
