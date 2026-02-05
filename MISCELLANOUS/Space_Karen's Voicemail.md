# 📻 Space Karen's Voicemail - SSTV Challenge

## 📋 Challenge Information

| Field | Value |
|-------|-------|
| **Difficulty** | MEDIUM-HARD |
| **Category** | MISC / Signals / Steganography |
| **Points** | 350-450 (suggested) |
| **Flag** | `CTF{aud10_c4n_b3_v1su4l_t00}` |

---

## 📖 Scenario

> *"We intercepted a strange transmission from Space Karen's satellite. It sounds like a dying fax machine. At the end someone asks 'Did you get the fax?' - but we can't find any fax. What is this?"*

Provide players with: `intercepted_msg.mp3` (or `.wav`)

---

## 🎯 The Technology: SSTV

**SSTV (Slow Scan Television)** is a method used by HAM radio operators to transmit images over audio frequencies.

- Used since the 1950s for sending pictures via radio
- The audio encodes pixel colors as different frequencies
- Takes 36-180 seconds to transmit a single image
- Sounds like screeching/beeping (dial-up modem vibes)

**Robot36** is a popular SSTV mode:
- 320×256 resolution
- 36 seconds transmission time
- Color encoding

---

## 🔍 Solution Walkthrough

### Step 1: Listen to the Audio
Player listens and hears:
1. Static noise
2. ~36 seconds of strange beeping/screeching
3. Voice: "Did you get the fax?"

The "fax" hint + the audio pattern should lead them to SSTV.

### Step 2: Research
Search for:
- "Audio that sounds like fax but isn't"
- "Beeping audio to image"
- "HAM radio image transmission"

→ Leads to: **SSTV**

### Step 3: Get SSTV Decoder

**Mobile Apps:**
- Android: **Robot36** (free, excellent)
- iOS: **SSTV Slow Scan TV** or **CQ SSTV**

**PC Software:**
- **RX-SSTV** (Windows)
- **QSSTV** (Linux)
- **Multimode** (Mac)

**Online:**
- Some web-based decoders exist but are less reliable

### Step 4: Decode the Audio

**Method A: Phone App (Easiest)**
1. Install Robot36 app
2. Play the audio file through speakers
3. Hold phone near speakers
4. App automatically detects Robot36 mode
5. Image appears line-by-line!

**Method B: PC Software**
1. Use virtual audio cable to pipe audio to SSTV software
2. Or play through speakers and use microphone input

### Step 5: View the Image
The decoded image shows a cat holding a sign with the flag!

---

## 🛠️ Generating the Challenge

### Requirements
```bash
pip install pysstv pillow pydub gtts numpy
```

Also need **ffmpeg** for MP3 conversion.

### Generate
```bash
python generate_sstv.py
```

This creates:
- `intercepted_msg.wav` / `.mp3` - The challenge file
- `flag_image.png` - The hidden image (keep secret!)

---

## 💡 Why This is "AI-Proof"

1. **Audio-to-image is not common** - AI won't easily recognize SSTV patterns
2. **Requires specific tooling** - Can't be solved with standard decoders
3. **Physical interaction** - Playing audio through speakers adds friction
4. **Niche knowledge** - HAM radio SSTV is not mainstream

---

## 📚 Learning Objectives

1. **Signal processing** - Understanding audio as data carrier
2. **Research skills** - Identifying unknown encoding formats
3. **HAM radio basics** - Learning about amateur radio techniques
4. **Tool discovery** - Finding niche decoding software

---

## 🗂️ Files

```
MISC/space-karen-sstv/
├── intercepted_msg.mp3   # Challenge file (give to players)
├── intercepted_msg.wav   # Alternative format
├── flag_image.png        # The secret image (keep hidden!)
├── generate_sstv.py      # Generator script
└── README.md
```

---

## 🔗 References

- [SSTV Wikipedia](https://en.wikipedia.org/wiki/Slow-scan_television)
- [Robot36 Android App](https://play.google.com/store/apps/details?id=xdsopl.robot36)
- [RX-SSTV Software](http://users.belgacom.net/hamradio/rxsstv.htm)
- [PySSTV Library](https://github.com/dnet/pysstv)

---

## 🏷️ Tags

`misc` `sstv` `audio` `signals` `ham-radio` `steganography`
