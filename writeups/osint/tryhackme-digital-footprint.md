# TryHackMe — Digital Footprint

> **Room:** [Digital Footprint](https://tryhackme.com/room/osintchallengeiv)  
> **Category:** OSINT  
> **Difficulty:** Easy  
> **Status:** Completed write-up  
> **Focus:** Image metadata, web archives, landmark research, and document metadata.

## Overview

This room follows a fictional company, ACME Jet Solutions, through four OSINT tasks. The investigation demonstrates how small traces in public data can be combined to establish a timeline and verify claims.

The notes below document the investigation techniques and the challenge answers. The residential-photo task is intentionally limited to the city-level result; this write-up does not reproduce residential coordinates or identify a private individual from document metadata.

## Task 1 — The Leaked Photo

**Question:** In which city was the photo taken?

### Methodology

1. Download the task image from the room.
2. Inspect the image metadata for embedded EXIF information.
3. Check whether GPS fields are present. EXIF GPS coordinates may omit directional context, so do not assume a hemisphere from the numeric values alone.
4. Compare the available geographic clues with visible context in the image.
5. Record only the city needed by the challenge, not the precise residential location.

### Answer

`THM{Johannesburg}`

**Takeaway:** Metadata can expose more information than the visible contents of an image. Before publishing images, review metadata and remove location data when it is not needed.

## Task 2 — Archived Company Website

**Question:** When was the website first published on the internet?

Target: `warc-acme.com/jef/`

### Methodology

1. Search the Internet Archive for the target domain and path.
2. If the Wayback Machine does not show a useful result, search the Internet Archive's item catalogue for the archived WARC record.
3. Open the item metadata and locate `Firstfiledate`.
4. Convert the timestamp using the required format: `YYYYMMDDHHMMSS`.

The archive record for this challenge reports `20160210224602` as the first-file timestamp.

### Answer

`THM{20160210224602}`

**Takeaway:** A domain's current appearance or a company's present-day claims do not establish when its web presence began. Archived captures provide historical evidence, but the timestamp should be described accurately as an archive record/capture date rather than automatically treated as legal proof of company incorporation.

## Task 3 — Mysterious Landmark

**Question:** What is the name of the building beside the landmark?

### Methodology

1. Identify the prominent monument in the task image using visual search and geographic context.
2. The monument is the **Spire of Dublin**.
3. Inspect the buildings immediately to its right in the image and verify the historical clue against reliable sources.
4. The building associated with Ireland's struggle for independence is the **General Post Office (GPO)**.
5. Use the English name requested by the room.

### Answer

`THM{General Post Office}`

**Takeaway:** Reverse-image search is a starting point, not proof. Confirm visual matches with maps, street-level context, and reliable historical references.

## Task 4 — Internal Documents

**Question:** What is the final flag?

### Methodology

1. Download the document supplied by the room.
2. Inspect its document properties and custom metadata fields.
3. Treat any personal or account identifiers found in metadata as sensitive. Do not publish or attempt to identify the private person behind an identifier.
4. For this lab, use only the challenge's intended flag as the completion evidence.

### Answer

`THM{Y0u_f0und_7h3_fin4l_fl4g!}`

**Takeaway:** Office documents can retain author names, usernames, timestamps, and custom properties. Review document metadata before sharing files publicly. In real investigations, avoid turning incidental identifiers into attempts to expose private individuals.

## Final Answers

| Task | Flag |
|---|---|
| 1 — The Leaked Photo | `THM{Johannesburg}` |
| 2 — Archived Company Website | `THM{20160210224602}` |
| 3 — Mysterious Landmark | `THM{General Post Office}` |
| 4 — Internal Documents | `THM{Y0u_f0und_7h3_fin4l_fl4g!}` |

## Tools and References

- [TryHackMe — Digital Footprint](https://tryhackme.com/room/osintchallengeiv)
- [Internet Archive — challenge WARC record](https://archive.org/details/warc-acme.com-jef)
- [ExifTool documentation](https://exiftool.org/)
- [Internet Archive Help](https://help.archive.org/)

## Lessons Learned

- Check image metadata, but validate coordinates and context before drawing conclusions.
- Search the Internet Archive catalogue when a direct Wayback lookup is inconclusive.
- Distinguish an archive capture timestamp from a company's legal founding date.
- Verify landmark identification with more than one source.
- Treat document metadata and account identifiers as potentially sensitive.
- Keep OSINT work within the scope of an authorized lab and report only the information needed to support the finding.
