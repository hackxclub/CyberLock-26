# 👻 The Ghost in the MFT - NTFS Internals Challenge

## 📋 Challenge Information

| Field | Value |
| ----- | ----- |
| **Difficulty** | HARD |
| **Category** | Digital Forensics - Filesystem Internals |
| **Points** | 400 (suggested) |
| **Flag** | `CTF{mft_gh0st_!n_tl13_dryw@ll_2o25}` |

---

## 📖 Challenge Scenario

> "The suspect was a high-level systems architect. When we seized his machine, his 'Work' drive was completely empty. No deleted files, no hidden partitions, and zero hits on standard keyword searches.
>
> During the exit interview, he smirked and said:
> *'You're looking for a tenant in a room, but I live inside the drywall of the address itself. I don't need a file; I am the resident of the $80 attribute.'*
>
> We have provided a raw image of his virtual drive. Find what he's hiding in the structure of the system."

---

## 🎯 Learning Objectives

1. **NTFS Architecture** - Understanding the Master File Table (MFT).
2. **Resident vs. Non-Resident Data** - Knowing that small files can live inside MFT records.
3. **MFT Attribute Analysis** - Identifying the `$DATA (0x80)` attribute.
4. **Data Recovery** - Recovering data from files marked as "Deleted" but still present in the MFT.

---

## 🔍 Investigation Files

- `evidence.vhd` (Raw Virtual Hard Disk Image)

---

## 💡 Hints

1. **The Drywall Metaphor:** In NTFS, the MFT is the "address book." If the data is "in the drywall," it means it's stored directly in the address book record, not on the disk clusters.
2. **Attribute $80:** This is the code for the `$DATA` attribute in an NTFS MFT record.
3. **Resident Data:** Search for files that were small enough (usually < 700 bytes) to be stored as "Resident."

---

## 🏷️ Tags

`forensics` `ntfs` `mft` `hex-analysis` `hardcore`
