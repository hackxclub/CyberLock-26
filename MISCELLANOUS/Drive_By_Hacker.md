# The Drive-By Hacker

**Category:** MISC / OSINT  
**Difficulty:** Medium-Hard  
**Points:** 400  

---

## 📡 Scenario

> *"We finally caught the laptop of a notorious hacker who's been hitting financial institutions across Asia. The bad news? Full-disk encryption. The good news? We managed to pull a memory dump before it locked up completely."*
>
> *"Our forensics team extracted something interesting—a cached list of Wi-Fi networks the device scanned moments before shutdown. The hacker was careless... or maybe they wanted us to find this."*
>
> *"Your mission: Use these wireless signatures to pinpoint the hacker's last known location. We need an address. We need a name. We need to know where they were hiding."*

---

## 📁 Files Provided

- `wifi_dump.csv` — Extracted wireless network scan cache

---

## 🎯 Objective

Find the hacker's hideout location and submit the flag.

**Flag Format:** `CTF{Name_Of_Specific_Location}`

> **Hint:** The flag is something you can read from street level—if you know where to look.

---

## 📋 Technical Notes

- BSSIDs (Basic Service Set Identifiers) are unique MAC addresses assigned to wireless access points
- Signal strength values are measured in dBm (more negative = weaker signal)
- SSIDs were scrubbed from the cache, but BSSIDs remain intact
- Not all entries may be useful—some could be mobile hotspots or spoofed addresses

---

## 💡 Hints (Use sparingly!)

<details>
<summary>🟢 Hint 1 (Free)</summary>

You can't Google a MAC address. You need a specialized database.
</details>

<details>
<summary>🟡 Hint 2 (-50 points)</summary>

Wardriving databases store user-submitted Wi-Fi locations. One of the biggest ones has been around since 2001.
</details>

<details>
<summary>🟠 Hint 3 (-100 points)</summary>

Look for BSSIDs that geographically cluster together. Not all of these are stationary access points.
</details>

<details>
<summary>🔴 Hint 4 (-150 points)</summary>

Once you have coordinates, you need "boots on the ground" vision. What would you see if you were standing there?
</details>

---

## 🔧 Solver Notes (ADMIN ONLY - DO NOT INCLUDE IN CTF)

<!--
SOLUTION WALKTHROUGH:

1. Participants must recognize they need a wardriving database (Wigle.net)

2. Create a Wigle.net account and use Advanced Search → Filter by BSSID

3. Search each BSSID from the CSV:
   - A0:D3:C1:4B:22:11 → Random/mobile hotspot (no fixed location)
   - 88:41:FC:9E:2A:7D → Shibuya area, Tokyo
   - F4:EC:38:AB:C1:09 → Shibuya area, Tokyo  
   - 2C:9D:1E:76:F8:33 → Shibuya area, Tokyo
   - 00:1A:2B:3C:4D:5E → Fake/unregistered MAC

4. Three BSSIDs triangulate to the same area: Shibuya Crossing, Tokyo

5. The coordinates point to the famous Starbucks overlooking Shibuya Crossing
   (Starbucks Shibuya Tsutaya)

6. Using Google Street View at those coordinates, participants can see the 
   iconic Starbucks sign on the building

FLAG: CTF{Starbucks_Shibuya_Tsutaya}

SETUP NOTES FOR CTF ADMINS:
- Before running this challenge, you MUST verify these BSSIDs exist in Wigle.net
- If they don't, find 3 real BSSIDs from Wigle that cluster near your target location
- Alternatively, if you have wardrivers on your team, submit real data to Wigle
- The decoy BSSIDs (A0:D3 and 00:1A) should NOT return results or should return 
  scattered/inconsistent locations

WHY AI CAN'T SOLVE THIS:
- AI cannot query Wigle.net database in real-time
- AI cannot view Google Street View
- BSSIDs are not indexed by search engines
- The physical observation step requires human eyes on Street View
- MAC addresses have no semantic meaning AI can reason about
-->

---

## 🚫 Anti-Cheat Measures

This challenge is designed to require:

1. **External database access** (not indexed by search engines)
2. **Account creation** on a third-party service
3. **Visual confirmation** via satellite/street imagery
4. **Spatial reasoning** to triangulate multiple data points

Automated solvers will fail because:

- MAC addresses are arbitrary identifiers with no searchable context
- The answer requires observing physical-world details
- No API or scraping shortcut exists for the visual confirmation step
