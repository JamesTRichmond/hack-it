# Old phone → mobile forensics practice

**Goal pillar:** Forensics skills  
**Status:** instructions written. Phone make, model, and OS are UNKNOWN.  
**Triage:** [e-waste-triage](../money-savers/e-waste-triage.md) #7  
**Finish order:** [HOW-TO-FINISH.md](../HOW-TO-FINISH.md) step 4. No lab VLAN required. Do not practice on a phone that still holds your real accounts.

## One-line purpose

Make the phone your own evidence item: plant data you wrote down, extract what you can, hash it, parse it, and report what the tool found and what it missed.

## Owned-gear constraint

Your phone only. Factory-reset it or use a fresh test account. Never extract someone else's device, including a "spare" that still has another person's account signed in.

## Why not a wall panel

A phone left on a charger forever is a swollen-battery risk, and an old phone gets no security updates. As a forensics specimen it gets used, then powered off and put away.

## What you are building

```mermaid
flowchart LR
  seed[1. Seed known test data] --> extract[2. Extract]
  extract --> hash[3. Hash the extraction]
  hash --> parse[4. Parse with ALEAPP or iLEAPP]
  parse --> verify[5. Score against the answer key]
  verify --> report[6. One-page report]
```

This is a logical extraction unless the phone is rooted or jailbroken. A logical extraction missing app sandbox data is a finding, not a failed lab.

## Breakdowns

### Prerequisites

- The phone, charged, with a cable that does data, not charge-only.
- A computer with enough free disk for the extraction plus the report.
- Android: platform-tools (`adb`). iPhone: `libimobiledevice` (`idevicebackup2`).
- [ALEAPP](https://github.com/abrignoni/ALEAPP) for Android or [iLEAPP](https://github.com/abrignoni/iLEAPP) for iOS. Releases are at [leapps.org](https://leapps.org/). Use a release build or `python aleapp.py` / `python ileapp.py` from source after `pip install -r requirements.txt`.

### Steps

1. **Record the device** before you reset it: make, model, OS version, whether it is rooted or jailbroken. Then factory-reset. Sign in only with a test account if you need one.
2. **Seed, and write the answer key first.** Plant items you can recognize later. Suggested set:
   - a text or note containing a unique string you choose
   - a photo taken at a time you write down
   - a saved Wi-Fi network name
   - a browser page you visit on purpose
   - one photo you then delete
   Write each item, the time, and where you put it. That list is the answer key. If you do not write it down, you cannot grade the tool.
3. **Extract.**
   - Android: enable Developer options, turn on USB debugging, accept the computer's fingerprint. `adb devices` must show the phone as `device`, not `unauthorized`. Pull what you can without root:
     ```bash
     mkdir -p android-logical
     adb pull /sdcard ./android-logical/sdcard
     adb bugreport ./android-logical/bugreport.zip
     ```
     This will not include other apps' private databases. Write that limit in the report. Do not root the phone just to get a fuller image unless you already intended to root this practice device, and say so in the notes.
   - iPhone: pair it, then take a local backup (Finder or `idevicebackup2 backup --full ./ios-backup`). Prefer an unencrypted backup for a practice phone so the parser can read it. Do not use your real iCloud backup.
4. **Hash** the extraction before you parse it. Parsing writes a report next to your work; keep the hash of the extraction, not of the report.
   ```bash
   cd android-logical && find . -type f -print0 | sort -z | xargs -0 sha256sum > ../android-logical.sha256 && cd ..
   ```
   Check later with `sha256sum -c android-logical.sha256` from inside the extraction folder. Use the iOS backup path the same way.
5. **Parse.** Create an empty output directory first. ALEAPP's CLI requires it.
   ```bash
   mkdir -p aleapp-report
   python aleapp.py -t fs -i android-logical -o aleapp-report
   ```
   `-t fs` is a folder of files. A zip of the same pull is `-t zip`. For iOS, run `python ileapp.py --help` and use the input type it lists for a local backup folder. If the flag is unclear, open `ileappGUI.py` or `aleappGUI.py` and point it at the same folder. Open the HTML report. Do not edit files inside the extraction after this.
6. **Score** the report against the answer key. For each planted item: found, found only in part, or missing. The deleted photo is the interesting one. Missing is allowed. Unexplained is not.
7. **Write one page** and store it outside the extraction folder:

```text
Device:
OS and build:
Extraction method: (adb pull / local backup) and what it cannot see
Tool and version:
Hash file: (path)  Check: (pass or fail, and the date)
Answer key:
  - item, time, result (found / partial / missing), where in the report
Gaps:
One sentence on what you would do differently next time:
```

### Failure modes

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| iPhone will not pair with current tools | The OS is older than the library | Record the tool version and the OS. That incompatibility is the finding. Do not keep retrying on a different computer until something "works" without writing down the failure. |
| `adb devices` says unauthorized | You did not accept the prompt on the phone | Accept it. Unplug and retry once. |
| ALEAPP report is nearly empty | Logical pull has no app databases | Expected without root. Say so. Do not present it as a full-file-system exam. |
| Hash check fails after parsing | The report or a thumbnail was written inside the extraction folder | Hash again only if you still have an untouched copy. Next time, write reports elsewhere. |
| Real accounts still on the phone | You skipped the reset | Stop. Reset. Do not parse your real life as the lab. |

## Utilization guide

Repeat with a different answer key. Second pass, plant something harder: a calendar event, a contact with a unique name, or a note inside an app. The point of the second pass is a wider gap list, not a prettier report.

The answer-key method is how forensic tools get checked. It is a clean story for a class or an interview: you know what was there, you know what the tool returned, you can say what the extraction type cannot see.

`blockdev` and disk images are the laptop's job, not the phone's. See role C on the [laptop page](../pentest-owned-gear/laptop-attack-box-and-target.md) when you want a full disk.

## Dynamic build list

| Step | Status | Notes | Last verified |
| --- | --- | --- | --- |
| Record make, model, OS; then factory-reset | todo | | |
| Install adb or libimobiledevice, and ALEAPP or iLEAPP | todo | | |
| Write the answer key, then plant the data | todo | Key first | |
| Extract without rooting just for the lab | todo | Record the limit | |
| Hash the extraction | todo | Manifest outside the folder | |
| Parse into a separate report directory | todo | | |
| Score every planted item and write the one-page report | todo | Pass test | |

## Pass test

The one-page report names every planted item as found, partial, or missing, and `sha256sum -c` on the extraction still passes.

## Personal notes / photos

| Fact | Your value |
| --- | --- |
| Make, model, OS | |
| Extraction type and tool version | |
| Date the hash check passed | |
| Where the report file lives (not in git if it contains planted account names) | |

## Sources

- [ALEAPP](https://github.com/abrignoni/ALEAPP) CLI: `python aleapp.py -t fs|zip|tar|gz|raw -i <input> -o <existing output dir>`
- [iLEAPP](https://github.com/abrignoni/iLEAPP) and the release index at [leapps.org](https://leapps.org/)
