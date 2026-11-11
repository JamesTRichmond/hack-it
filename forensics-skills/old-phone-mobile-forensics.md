# Old phone → mobile forensics practice

**Goal pillar:** Forensics skills  
**Status:** skeleton. Phone make, model, and OS version are UNKNOWN until personal notes are filled.  
**Triage:** [e-waste-triage](../money-savers/e-waste-triage.md) #7

## One-line purpose

Turn an old phone into your own evidence item: seed it, extract it, parse it, write the report.

## Owned-gear constraint

Your phone only. Sign out of real accounts first, or use a fresh test account. Never extract someone else's device.

## Why not the post's use

A wall panel or camera phone stays plugged in 24/7 (swelling risk) and gets no security updates. As a forensics specimen it gets used, then put away.

## Visualizations

```mermaid
flowchart LR
  seed[1. Seed known test data] --> extract[2. Extract]
  extract --> hash[3. Hash the extraction]
  hash --> parse[4. Parse: ALEAPP / iLEAPP]
  parse --> verify[5. Did you find everything you planted?]
  verify --> report[6. Write findings report]
```

## Breakdowns

### Prerequisites
- The phone, charged, with a working cable
- Android: `adb` (Android platform tools). iPhone: `libimobiledevice`.
- ALEAPP (Android) or iLEAPP (iOS): free, open-source parsers

### Steps
1. **Seed.** Factory reset, then plant data you'll look for later: texts, photos at known times, a saved Wi-Fi network, browser history, a deleted photo. Write it all down with timestamps. That list is your answer key.
2. **Extract.**
   - iPhone: make a local backup with `idevicebackup2`.
   - Android: enable USB debugging and pull what `adb` can reach. A full file-system extraction needs root, so note what you could and couldn't get.
3. **Hash** the extraction. It's a folder, not one file, so build a manifest of every file and store it outside the folder:
   ```bash
   cd phone-extraction && find . -type f -print0 | sort -z | xargs -0 sha256sum > ../phone-extraction.sha256 && cd ..
   ```
   To re-check later: `cd phone-extraction && sha256sum -c ../phone-extraction.sha256`.
4. **Parse** with iLEAPP or ALEAPP. Open the HTML report.
5. **Verify** against your answer key. What showed up? What was missing? Did the deleted photo survive?
6. **Report.** One page: device, method, hash, findings, gaps.

### Failure modes
- **iOS too old.** Very old iPhones (e.g. the iPhone 3G in the source post) may not pair with current tools. Write that down as a finding.
- **Android locked down.** No root means a logical extraction only. That's normal; record the limit.
- **Real data on it.** Don't practice on a phone that still holds your real life.

## Utilization guide
- Repeat with a different seed set each time and try a harder plant: app data, location history.
- The answer-key method mirrors how forensics tools get validated. It's a good interview story.

## Dynamic build list

| Step | Status | Notes | Last verified |
|------|--------|-------|---------------|
| Record phone make/model/OS | todo |  |  |
| Install adb or libimobiledevice | todo |  |  |
| Seed + answer key | todo |  |  |
| Extract + hash | todo |  |  |
| Parse + verify + report | todo |  |  |

## Personal notes / photos
