<img src="Jamf%20EA%20Scripts%20Icon.png" alt="Jamf EA Scripts" width="128">

# Initial OS Install Date EA
![platform][platform-Jamf-shield] ![language][language-zshell-shield]

**macOS** extension attribute for use in **Jamf Pro** that reports the date macOS was first set up on a Mac computer, based on the `.AppleSetupDone` file.

---

## Overview

| Extension Attribute | Reads Local File | Jamf Date Format | Fallback Date | API Calls | Logging |
|---------------------|------------------|------------------|---------------|-----------|---------|
| Initial OS Install Date EA | ✅ | ✅ | ✅ | ❌ | ❌ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Checks for the `.AppleSetupDone` file created when Setup Assistant finishes
- Reads the file's last modified date and time
- Formats the date for the Jamf Pro **Date** data type
- Returns a fallback date if the file doesn't exist

---

## Where It Looks

**Setup Assistant completion file:**
```
/var/db/.AppleSetupDone
```

**System-level paths:**
- `/usr/bin/stat`

---

## How It Works

1. **Check for the setup file**
   - Looks for `/var/db/.AppleSetupDone`

2. **Read the modified date**
   - If the file exists, runs `/usr/bin/stat` to get its last modified time
   - Formats the output as `YYYY-MM-DD HH:MM:SS` so Jamf Pro can store it as a Date

3. **Fall back if missing**
   - If the file doesn't exist, sets the result to `1975-07-22 14:30:00`

4. **Report to Jamf Pro**
   - Echoes the value wrapped in `<result></result>` tags

---

## Usage

Intended to be deployed as a Jamf Pro extension attribute:

- Runs as root automatically during inventory update
- Scoped to all managed Mac computers
- Set the extension attribute's **Data Type** to `Date` and **Input Type** to `Script`

---

## Notes for Developers

- The fallback date `1975-07-22 14:30:00` is a placeholder so missing files are easy to find with a smart group or advanced search (e.g. *Initial OS Install Date EA* `before` `1976-01-01`)
- If `stat` fails while the file exists, errors are sent to `/dev/null` and the result comes back empty
- The date is the file's modified time in the Mac computer's local time zone, not UTC
- Erasing the Mac computer or reinstalling macOS and running Setup Assistant again creates a new `.AppleSetupDone`, so the date resets
- Anything that touches or recreates `.AppleSetupDone` (e.g. scripts that skip Setup Assistant) will also change the reported date

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green