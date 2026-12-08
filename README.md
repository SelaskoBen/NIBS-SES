# NIBS-SES - The Non-Invasive Brain Stimulation Side Effect Scale

The NIBS-SES is an open-access questionnaire that measures the side effects and tolerability of non-invasive brain stimulation, including transcranial magnetic stimulation (TMS), transcranial electrical stimulation (tES), and transcranial ultrasound stimulation (tUS). It is designed for repeated use across sessions and records both the acute effects during a session and the delayed effects between sessions.

This repository is the primary archive of the NIBS-SES and holds all updated versions. Version 1.1 is also on the Open Science Framework (https://doi.org/10.17605/OSF.IO/XZ3NB), where projects can no longer be updated after February 19, 2027.

## Content

The NIBS-SES has two parts. For each listed effect, participants indicate whether it occurred and rate how unpleasant it was from 0 to 4. For effects between sessions, they also give the duration in hours or mark the effect as ongoing. Open fields record any other effects.

- **Between sessions** (since the previous treatment): headache, neck pain, dizziness, sleepiness or fatigue, difficulty concentrating, scalp itching, scalp tingling, change in mood, nausea, and the impact on daily activities.
- **During the session just completed**: overall tolerability, headache, neck pain, dizziness, sleepiness or fatigue, scalp redness, scalp itching, scalp tingling, scalp burning or heating, muscle twitching, and local pain or discomfort with its location.
- **Context**: caffeine, nicotine, alcohol, antihistamines, painkillers, sedatives and sleep medication in the last 24 hours, changes in medication, and sleep the night before.

## Publication

Please find the [accompanying open-access publication in Brain Stimulation here](https://doi.org/10.1016/j.brs.2026.103252). When you use the NIBS-SES, please cite this article.

Selaskowski, B., Koelsch, C., Baeken, C., Blumberger, D. M., Brunoni, A. R., Hurlemann, R., Lerma-Usabiaga, G., Noda, Y., Paz-Alonso, P. M., Rivadulla, C., Sun, J., Venkatasubramanian, G., Sack, A. T., Rossi, S., Valero-Cabré, A., & Kiebs, M. (2026). The Non-Invasive Brain Stimulation Side Effect Scale (NIBS-SES): development of a brief, multilingual questionnaire for monitoring adverse effects in transcranial magnetic, electrical and ultrasound stimulation. Brain Stimulation, 19(6), 103252. https://doi.org/10.1016/j.brs.2026.103252

This repository holds copies of the [article](Publication/Selaskowski_2026_BrainStimulation_NIBS-SES.pdf) and the [supplement](Publication/Selaskowski_2026_BrainStimulation_NIBS-SES_Supplement.pdf). Both are open access under CC BY 4.0.

## Languages

The NIBS-SES was professionally translated and reviewed by field experts and is available in 16 languages.

| Language | Folder |
|---|---|
| [العربية (Arabic)](Arabic/README.md) | [Arabic](Arabic/) |
| [Euskara (Basque)](Basque/README.md) | [Basque](Basque/) |
| [Català (Catalan)](Catalan/README.md) | [Catalan](Catalan/) |
| [Nederlands (Dutch)](Dutch/README.md) | [Dutch](Dutch/) |
| [English (original version)](English/README.md) | [English](English/) |
| [Français (French)](French/README.md) | [French](French/) |
| [Galego (Galician)](Galician/README.md) | [Galician](Galician/) |
| [Deutsch (German)](German/README.md) | [German](German/) |
| [हिन्दी (Hindi)](Hindi/README.md) | [Hindi](Hindi/) |
| [Italiano (Italian)](Italian/README.md) | [Italian](Italian/) |
| [日本語 (Japanese)](Japanese/README.md) | [Japanese](Japanese/) |
| [한국어 (Korean)](Korean/README.md) | [Korean](Korean/) |
| [中文（简体） (Mandarin Chinese)](Mandarin/README.md) | [Mandarin](Mandarin/) |
| [فارسی (Persian)](Persian/README.md) | [Persian](Persian/) |
| [Português (Portuguese)](Portuguese/README.md) | [Portuguese](Portuguese/) |
| [Español (Spanish)](Spanish/README.md) | [Spanish](Spanish/) |

## Files

The current version is 1.1. Each language folder contains the following files. Import instructions for each platform are given in Section 5 of the user manual.

- **Questionnaire PDF** for paper-and-pencil use
- **REDCap**, instrument ZIP
- **Qualtrics**, .qsf file
- **SoSci Survey**, .xml file (one file with all 16 languages, identical in every folder)
- **User manual**

The digital versions store the 0 to 4 rating scales as 1 to 5. Subtract 1 from each stored rating to obtain the 0 to 4 score of the questionnaire. Answers to yes/no questions are stored as 1 (yes) and 2 (no). The user manual describes administration, data coding and the import of the digital versions.

The table [items/NIBS-SES_items_v1.1.csv](items/NIBS-SES_items_v1.1.csv) lists the wording of all items in the 16 languages.

## Q&A

**Which stimulation methods is the NIBS-SES for?**\
Based on a literature review of adverse effects across methods, a shared item set was developed for transcranial magnetic stimulation (TMS), transcranial electrical stimulation (tES) such as transcranial direct current stimulation (tDCS) and transcranial alternating current stimulation (tACS), and transcranial ultrasound stimulation (tUS or TUS) / transcranial focused ultrasound (tFUS).

**Can it be used in every session?**\
Yes. It was developed for session-by-session use and routine monitoring across multiple sessions.

**Does it separate effects during a session from effects between sessions?**\
Yes. One part covers the session just completed, the other the time since the previous session.

**Can it be used in accelerated protocols?**\
The questions on effects between sessions refer to the time since the previous session, even if it took place on the same day. Of note, the NIBS-SES has not yet been validated in accelerated TMS protocols.

**Which languages are available?**\
The English version of the NIBS-SES has been professionally translated into 15 languages: Arabic, Basque, Catalan, Dutch, French, Galician, German, Hindi, Italian, Japanese, Korean, Mandarin Chinese, Persian, Portuguese and Spanish.

**Is there a digital version?**\
Yes. Ready-to-import files for REDCap, Qualtrics and SoSci Survey are available in all 16 languages.

**How was it developed?**\
The items were adapted based on a literature review of adverse effects in TMS, tES and tUS covering 6,415 participants and on patient-reported data from 851 TMS sessions. An international expert panel then refined the items.

**Can I use, adapt or translate it?**\
Yes, including in clinical and commercial settings, under CC BY 4.0 with citation of the **[original development publication](https://doi.org/10.1016/j.brs.2026.103252)**.

## Version history

- Repository update (December 2026). Article and supplement added, README with an overview of the items and a Q&A.
- Version 1.1 (November 2026). DOI of the publication in the footer, layout corrections for cut-off table cells in the PDFs, minor spelling corrections and corrected Basque response anchors. REDCap versions added.
- Version 1.0 (June 2026). First release.

## License

The NIBS-SES is open access under CC BY 4.0. You can use, share, adapt, and translate, including for clinical and commercial work, as long as you credit the [source](https://doi.org/10.1016/j.brs.2026.103252).

## Feedback and corrections

We welcome feedback of any kind. If you notice a formatting error or a translation issue, please get in touch through nibs-ses.com or write to the corresponding author of the publication.

## More information

https://nibs-ses.com

<sub>Keywords: side effects questionnaire, adverse effects questionnaire, side effects, adverse effects, adverse events, tolerability, safety monitoring, patient-reported outcome, non-invasive brain stimulation, NIBS, brain stimulation, neuromodulation, transcranial magnetic stimulation, TMS, repetitive transcranial magnetic stimulation, rTMS, theta burst stimulation, TBS, iTBS, deep transcranial magnetic stimulation, dTMS, accelerated transcranial magnetic stimulation, aTMS, priming transcranial magnetic stimulation, synchronized transcranial magnetic stimulation, multi-locus TMS, low-intensity repetitive TMS, LI-rTMS, repetitive magnetic temporal interference, rTMI, transcranial electrical stimulation, tES, transcranial direct current stimulation, tDCS, transcranial alternating current stimulation, tACS, transcranial random noise stimulation, tRNS, temporal interference stimulation, transcranial ultrasound stimulation, tUS, TUS, transcranial focused ultrasound, transcranial focused ultrasound stimulation, tFUS, focused ultrasound, FUS, low-intensity focused ultrasound, low intensity focused ultrasound stimulation, LIFU, LIFUS, low intensity focused ultrasound pulsing, LIFUP, low intensity transcranial ultrasound, low intensity transcranial ultrasound stimulation, LITUS, pulsed ultrasound stimulation, pulsed transcranial ultrasound stimulation, pTUS, transcranial pulsed ultrasound stimulation, tPUS, transcranial pulse stimulation, TPS, ultrasound neuromodulation, REDCap instrument, Qualtrics survey, SoSci Survey, multilingual questionnaire, open access</sub>
