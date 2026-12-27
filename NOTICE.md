# Notices

An unmodified copy of the files listed in `manifest.json`, taken from https://tilawa.dev/v3/ on
27 December 2026 and checked against its sha256 hashes. They are what @tilawa/core 2.5.1 downloads
in the browser.

## Models (`models/`)

Tilawa v3 full and lite trackers and the v5 word verifier, Copyright (c) 2026 yazinsai,
MIT licence (`LICENSE`). https://github.com/yazinsai/tilawa

The trackers were trained on these sources, as listed in each model's `manifest.json`:

- `tarteel-ai/tlog`, by Tarteel: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
- `Salama1429/tarteel-ai-everyayah-Quran`, `azizbekphd/ikhlas_recitations`,
  `obadx/muaalem-annotated-v3`, `obadx/qdat`, `sobolev210/quran-recitation-errors`: MIT
- `rabah2026/Quran-Ayah-Corpus`, `zaibihassan/Quranic-Recitation-Data`: Apache-2.0
- `fawazahmed0/quran-audio`: CC0-1.0
- recordings contributed to tilawa.dev with consent

The model architecture and export follow k2-fsa/icefall (Apache-2.0).

## Quran reference (`reference/ref-v3.json`)

Derived from the Tanzil Uthmani text, phonemized with quran-transcript
(https://github.com/obadx/quran-transcript, MIT, Copyright (c) 2024 The Holy Quran Technologies team;
the licence wording is the same as in `LICENSE`).

    Tanzil Quran Text (Uthmani, Version 1.1)
    Copyright (C) 2007-2024 Tanzil Project
    License: Creative Commons Attribution 3.0

    This copy of the Quran text is carefully produced, highly
    verified and continuously monitored by a group of specialists
    at Tanzil Project.

    TERMS OF USE:

    - Permission is granted to copy and distribute verbatim copies
      of this text, but CHANGING IT IS NOT ALLOWED.

    - This Quran text can be used in any website or application,
      provided that its source (Tanzil Project) is clearly indicated,
      and a link is made to tanzil.net to enable users to keep
      track of changes.

    - This copyright notice shall be included in all verbatim copies
      of the text, and shall be reproduced appropriately in all files
      derived from or containing substantial portion of this text.

    Please check updates at: http://tanzil.net/updates/

## ONNX Runtime Web 1.30.0 (`runtime/ort/1.30.0/`)

Copyright (c) Microsoft Corporation, MIT licence. See `LICENSE` and `ThirdPartyNotices.txt` beside
the files.
