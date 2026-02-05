# 🍕 A Slice of Insecurity

**Category:** Network Forensics / Scripting  
**Difficulty:** Medium

## 🚩 Challenge Overview
The office network was compromised shortly after a suspicious phishing incident involving a "Free Pizza" link. A network administrator managed to grab this PCAP file during the peak of the breach.

Amidst a flood of network noise, ICMP pings, and unauthorized day-trading traffic, a secret conversation took place between three employees. It seems they were trying to hide their tracks using a "64-step encoding" method.

**Your Mission:** Analyze the communication between Alice, Bob, and Susan to determine what happened and recover the hidden flag.

To solve The Pepperoni Protocol, a player must systematically peel away the layers of intentional network noise to find the hidden conversation. Here is the step-by-step writeup.

## 📝 Writeup: Solving "A Slice of Insecurity"

### Step 1: Assessing the Chaos
When you first open the .pcap file, you are greeted by a wall of colorful traffic.

- **Pink/Gray:** ICMP Pings flooding the network.
- **Light Blue:** Raw UDP packets containing junk data.
- **Green:** Scattered HTTP requests for /office-policy.html and other fake pages.

### Step 2: Filtering the Protocol Noise
To find the real "gossip," you need to remove the background noise. In the Wireshark display filter bar, enter the following to hide the automated "Chaos" traffic:

```
!(udp or icmp or http)
```

This leaves you with the core TCP traffic.

### Step 3: Identifying the Secret Port
Looking at the remaining packets, you will notice a recurring connection on Port 65432. Standard web traffic usually uses Port 80 or 443, so a high-number port like this is a massive red flag.

1. Right-click any packet where the destination or source port is 65432.
2. Select Follow -> TCP Stream.

### Step 4: Tracking the Conversation
The "Follow Stream" window will reveal the chat between Alice, Bob, and Susan.

Read through the "office gossip" about the phishing training.

Look for the turning point where Alice says: "Well, if you get locked out, use this recovery string..." or mentions the "64-step encoding."

### Step 5: Extracting the Payload

You will find a suspicious string at the end of the conversation:

```
RkxBR3tTVVNBX05fQ0wxQ0szRF9USDNfUDFaWjRfTDFOS30=
```

### Step 6: Decoding the Flag
As hinted by Alice's mention of "Base" and the characteristic `==` padding at the end of the string, this is Base64 encoding. Use a terminal or an online decoder to reveal the flag:

```bash
echo "RkxBR3tTVVNBX05fQ0wxQ0szRF9USDNfUDFaWjRfTDFOS30=" | base64 --decode
```

**Final Flag:** `FLAG{SUSA_N_CL1CK3D_TH3_P1ZZ4_L1NK}`

## ## Summary of Tools Used

- **Wireshark:** For packet analysis and stream following.
- **Display Filters:** `tcp.port == 65432` to isolate the target.
- **Base64 Decoder:** To translate the final payload.

## ## 💡 Hints

- Susan mentions clicking a link. Check if there are any HTTP requests that look out of place.
- Alice mentions a "64-step encoding." If you find a string that looks like gibberish but ends in `==`, you might want to look into Base64 decoding.
- **Pro-Tip:** If the packet list is too crowded, try filtering for `tcp.port == 65432` or follow the TCP streams for the target IPs.

## 🏁 Flag Format

`CTF{...}`

Good luck, Detective. Don't let the pepperoni distract you.
