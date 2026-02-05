# 📂 Labyrinth of the Lost Ledger

**Category:** Scripting / OSINT  
**Difficulty:** Medium

## 🚩 Challenge Overview
An employee recently left the firm on bad terms. Before her departure, a senior partner requested the records for a high-profile client. Instead of handing them over, the employee dumped the entire office archive into a massive, nested alphabetical nightmare to slow us down.

We know the client's first name is "Chrissa", but their surname—which serves as the decryption key for our vault—is hidden somewhere inside 75,000 files. Manually searching is not an option.

**Your Mission:** Navigate the alphabetical labyrinth of folders and files programmatically to locate the record for "Chrissa" and recover the hidden flag.

## 📝 Writeup: Solving "Labyrinth of the Lost Ledger"

### Step 1: Assessing the Chaos

When you unzip `Office_Archive.zip`, you are greeted by a confusing, deeply nested directory structure.

- **Top Level:** 100 folders named alphabetically (a, b, c... cv).
- **Sub Level:** Each top folder contains 25 sub-folders (a_a, a_b...).
- **File Level:** Each sub-folder contains 30 CSV files (record_1.csv... record_30.csv).

### ### Step 2: Filtering the Search Space

To find the specific record, you need to search through the content of every CSV file across all 2,500 directories simultaneously. Attempting to click through these manually would take hours.

### Step 3: Identifying the Search Tool

Looking for a specific string ("Chrissa") inside text files is a classic job for recursive search tools. Standard command-line utilities are the most efficient way to "crawl" the labyrinth.

- **On Linux/macOS:** Use grep.
- **On Windows:** Use PowerShell.

### ### Step 4: Tracking the Target

Run a recursive search command from the root of the Office_Archive folder.

**Using Grep:**
```bash
grep -r "Chrissa" .
```

**Using PowerShell:**
```powershell
Get-ChildItem -Recurse | Select-String "Chrissa"
```

### ### Step 5: Extracting the Payload

The search tool will point you to a specific file path and display the matching line.

**Example Output:**
```
Office_Archive/cv/cv_m/record_12.csv:Chrissa,FLAG{DID_YOU_FIND_ME}
```

### Step 6: Decoding the Flag

Open the identified CSV file to confirm the data. The "Surname" column for the entry "Chrissa" contains the flag string.

**Final Flag:** `FLAG{Dell}`

## ## 🛠️ Summary of Tools Used

- **Terminal/CLI:** For high-speed recursive searching.
- **Grep / Select-String:** To find specific text within thousands of files.
- **CSV Viewer:** To verify the final record.

## ## 💡 Hints

- The archive uses a standard alphabetical naming logic (A-Z, then AA, AB...). Don't let the folder names distract you; the content is what matters.
- If your search returns too many results, remember the first name is exactly "Chrissa". Use word-matching flags like `grep -w` to narrow it down.
- **Pro-Tip:** If you are on Windows and don't have a terminal, you can write a short Python script using `os.walk()` to find the file for you.
- Beware of Fake Flags

## 🏁 Flag Format

`FLAG{...}`
