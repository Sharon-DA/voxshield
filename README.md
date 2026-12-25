# VoxShield

**Detecting cloned voices in Nigerian speech and compressed voice notes**

Team NileNexus, Nile University of Nigeria · Huawei ICT Competition 2026–2027, Innovation Competition (Topic 1: Creating Innovative AI Applications Powered by Huawei Cloud)

> **Status: design stage.** The prototype build starts in week 1 of the competition. This repository will be updated as each part is built. No results have been measured yet.

## The problem

Free voice-cloning tools can copy someone's voice from a few seconds of audio. Scammers use these copies to send urgent voice notes asking for money while pretending to be a relative, a colleague or a bank officer.

Synthetic-speech detectors already exist, but most are trained and tested on studio-quality English. Research shows they perform worse on other languages and on compressed audio, which is exactly what a voice note is. We found no published evaluation on Nigerian-accented English or Nigerian languages over compressed voice notes.

## What VoxShield does

A user uploads a suspicious voice note. VoxShield checks the audio quality, analyses it for signs of synthetic speech and returns one of three results:

- **Synthetic indicators detected**
- **No strong synthetic indicators**
- **Inconclusive**

Every result comes with advice to confirm the request through a trusted, independent channel. VoxShield does not identify speakers, prove a message is genuine or decide whether a message is a scam.

## Planned approach

```
audio upload → validation and decoding → signal-quality check
→ speech embeddings + anti-spoofing classifier → calibrated score or "inconclusive"
→ result with verification advice
```

- **Baseline:** an LFCC-based anti-spoofing model.
- **Main model:** a pretrained self-supervised speech encoder with a lightweight classifier, adapted with local data.
- **Compression-aware training:** the same codec simulation (Opus for voice notes, AMR for phone calls) is applied to genuine and synthetic audio.
- **Languages:** Nigerian-accented English first, then one Nigerian language (initially Yoruba, depending on data access).

## Planned Huawei Cloud services

| Service | Use |
| --- | --- |
| ModelArts | Train, track and serve the detector |
| OBS | Licensed, access-controlled training audio and model versions |
| ECS | FastAPI verification service and web app |
| RDS | Anonymous analysis records (no audio) |
| DCS (Redis) | Queue analysis jobs |
| CodeArts Agent | Help generate code and tests |

## Targets (not yet achieved)

- At least 15% relative reduction in equal error rate (EER) compared with the unadapted baseline on our local, compressed test set
- False-alarm rate on genuine Nigerian speech reported separately for each language and audio condition
- Median processing under 5 seconds for a 10-second clip

## Roadmap

- [ ] Weeks 1–2: confirm data licences and consent; build the baseline and the upload flow
- [ ] Weeks 3–4: adapt the classifier; robustness tests; "inconclusive" option
- [ ] Weeks 5–6: deploy on Huawei Cloud; held-out tests; demo rehearsal

## Responsible use

Voices are recorded and cloned only with written consent. The product has no voice-cloning feature. Uploaded audio is deleted after analysis by default, and a VoxShield result should never be used alone to approve a payment or accuse a person.

## Team

- Sharon Akumba (team leader)
- Goodluck Jesse Kassa
- Daniel Olugbule
