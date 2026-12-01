# TryHackMe: Digital Footprint

> **Room:** [Digital Footprint](https://tryhackme.com/room/osintchallengeiv)  
> **Category:** OSINT  
> **Difficulty:** Easy  
> **Status:** Completed  
> **Focus:** Image metadata, web archives, landmark research, and document metadata.

## Overview

I completed the Digital Footprint room to practise using public information to investigate a company's online history and verify clues from different sources.

The room follows the fictional company ACME Jet Solutions through four OSINT tasks. In this write-up, I have documented my findings, the approach I used to reach them, and the main lessons I took from the investigation.

For the residential-photo task, I have recorded only the city-level answer. I have not included precise residential coordinates or attempted to identify a private individual from document metadata.

## Task 1: The Leaked Photo

**Question:** In which city was the photo taken?

### My approach

1. I downloaded the image provided in the room.
2. I examined the image for available metadata, including EXIF information.
3. I checked the geographic clues and considered the limitations of image metadata. GPS values need to be interpreted carefully because coordinate values alone may not provide all the directional context.
4. I compared the available clues with the visible context in the photograph.
5. I kept my finding to the city requested by the challenge rather than documenting the precise residential location.

### Answer

`THM{Johannesburg}`

### What I learned

I was reminded that an image can reveal more than what is visible in the photograph. Metadata may contain information that the person who uploaded the image did not intend to share. I should review and remove unnecessary location metadata before publishing images.

## Task 2: Archived Company Website

**Question:** When was the website first published on the internet?

**Target:** `warc-acme.com/jef/`

### My approach

1. I looked for historical records of the target domain and path in the Internet Archive.
2. I used the archived WARC record as an additional source of historical information.
3. I checked the item metadata and located the `Firstfiledate` field.
4. I used the timestamp in the format requested by the room: `YYYYMMDDHHMMSS`.

The archive record provided the timestamp `20160210224602`.

### Answer

`THM{20160210224602}`

### What I learned

I learned to look beyond a website's current content when checking claims about its history. Archived records can provide useful historical evidence. I also need to distinguish an archive timestamp from a company's legal incorporation or founding date. Those are not automatically the same thing.

## Task 3: Mysterious Landmark

**Question:** What is the name of the building beside the landmark?

### My approach

1. I examined the image and used its visual and geographic clues to identify the landmark.
2. I identified the monument as the **Spire of Dublin**.
3. I focused on the building to the right of the monument and checked the historical clue provided in the task.
4. I identified the building as the **General Post Office (GPO)**.
5. I used its English name, as requested by the challenge.

### Answer

`THM{General Post Office}`

### What I learned

I learned not to treat a reverse-image search result as final proof. I should compare visual clues with maps, surrounding buildings, and reliable historical sources before settling on an identification.

## Task 4: Internal Documents

**Question:** What is the final flag?

### My approach

1. I downloaded the document provided by the room.
2. I examined the document properties and metadata relevant to the challenge.
3. I treated personal and account identifiers as sensitive information and did not use them to identify a private individual.
4. I recorded the challenge flag as the result of this task.

### Answer

`THM{Y0u_f0und_7h3_fin4l_fl4g!}`

### What I learned

I learned that office documents can retain metadata such as author names, usernames, timestamps, and custom properties. I should check document metadata before sharing files. I also need to handle incidental personal identifiers carefully, even when I encounter them during an investigation.

## Final Answers

| Task | Flag |
|---|---|
| 1: The Leaked Photo | `THM{Johannesburg}` |
| 2: Archived Company Website | `THM{20160210224602}` |
| 3: Mysterious Landmark | `THM{General Post Office}` |
| 4: Internal Documents | `THM{Y0u_f0und_7h3_fin4l_fl4g!}` |

## Tools and References

- [TryHackMe: Digital Footprint](https://tryhackme.com/room/osintchallengeiv)
- [Internet Archive: challenge WARC record](https://archive.org/details/warc-acme.com-jef)
- [ExifTool documentation](https://exiftool.org/)
- [Internet Archive Help](https://help.archive.org/)

## Lessons I Took Away

- I should inspect image metadata and validate geographic clues before drawing conclusions.
- I can use the Internet Archive catalogue when a direct Wayback Machine lookup does not provide enough information.
- I need to distinguish an archive capture timestamp from a company's legal founding date.
- I should verify landmark identifications using more than one reliable source.
- I should treat document metadata and account identifiers as potentially sensitive.
- I should keep OSINT investigations within the scope of an authorized lab and document only the information needed to support my findings.
