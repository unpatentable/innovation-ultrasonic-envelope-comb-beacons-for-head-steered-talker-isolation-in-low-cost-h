# Ultrasonic Envelope Comb Beacons for Head-Steered Talker Isolation in Low-Cost Hearing Devices

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Sensory Augmentation](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=sensory-augmentation)

---

### Why We Invented This Technology
Roughly 430 million people have disabling hearing loss (WHO), about 80% in low- and middle-income countries, yet fewer than 1 in 5 who need a hearing aid have one, and even users abandon devices because conventional aids amplify everything and fail in noisy markets, classrooms and family gatherings. Untreated loss drives social isolation, lost schooling and income, and is the largest modifiable midlife risk factor for dementia; WHO puts the global cost near US$1 trillion per year. Since 2023, real-time neural target-speech extraction (speaker-conditioned and gaze/attention-steered separation running at millisecond-scale latency), sub-milliwatt edge neural accelerators, and over-the-counter regulatory pathways have converged, so speech-in-noise selectivity that was confined to laboratory GPUs can now plausibly fit in a sub-$50 self-fitted device. These figures are from memory, not checked by a search in this session.

### The Innovation
## Abstract
A talker-worn pendant reduces its wearer's voice to eight slow band envelopes and radiates them as a narrowband comb of amplitude-modulated tones near 40 kHz. Because the ultrasound spreads through the same air as the voice, each tone's amplitude at a listener's ear physically predicts that talker's direct-sound level there. The prediction is weighted by a 12 mm forward-facing horn, which is directional at an 8.6 mm wavelength but not at audio wavelengths. The ear unit divides this prediction by its own microphone's band levels to form a ratio mask on natural sound, with roughly 4–6 ms latency. It needs no radio, pairing, neural network or audiologist.

## Background & Prior Work
Affordable amplifiers and two-microphone directional aids offer only about 5 dB of directivity, because an ear-sized aperture is far smaller than speech wavelengths. Neural target-speech extraction (Veluri et al., "Look Once to Hear", CHI 2024) needs embedded-CPU inference. RF remote microphones (Roger-class, Auracast) need pairing and codecs, and they replace natural sound.

The search found three close precedents:
- **Infrared FM with capture:** US 8,218,785 gives each talker a body-worn microphone and sends FM audio over infrared to narrow-angle receivers, using FM capture for multi-talker selection.
- **Ultrasonic FM speech links:** US 5,539,705 and US 6,363,139 describe airborne-ultrasound speech links, the latter including hearing-aid receivers.
- **Ultrasonic assisted listening:** WO2014043543A1 demodulates an ultrasonic carrier electronically at the listener.

All of these transmit the audio itself, which needs several kilohertz of carrier bandwidth and substitutes a monaural feed for the acoustic scene. Separately, ideal time-frequency masking (Wang et al., JASA 2009) shows that masks computed from the clean target restore intelligibility, but the listener's device never has the clean target. This concept sends only the mask's numerator.

## Competitive Landscape & Strategic Edge
Sonova (Roger), Bluetooth LE Audio/Auracast, EssilorLuxottica (Nuance Audio), Apple's hearing-aid mode and over-the-counter brands all place the separation burden on the listener's processor or on an audio radio link. Two blind spots follow:
- **The talker's device already knows the answer.** A microphone near the mouth holds the clean spectro-temporal envelope that listener-side algorithms spend milliwatts inferring.
- **The air can carry and scale it.** An acoustic carrier inherits the voice's spherical spreading, so it delivers a range-scaled target-level estimate with no ranging, and it gives a centimetre aperture real directivity.

The edge is commodity parts (40 kHz piezo emitter, ultrasound-capable MEMS microphone, sub-dollar microcontroller), no pairing or licensing, and graceful fallback to an ordinary amplifier.

## Core Concept
**Principle.** The system has a talker-worn beacon pendant and a listener's ear unit. The beacon measures its wearer's voice at 15–20 cm from the mouth in K = 8 bands and emits tone k with pressure amplitude proportional to the band-k voice pressure envelope. Both voice and tone spread spherically from nearly the same point, so at the ear

p_tone,k(r) = κ · p_voice,k(r) · A(r) · D_tx(θ_t) · D_rx(θ_l)

where κ is a standardized constant, A(r) is excess ultrasonic absorption, and D_tx and D_rx are the emitter and horn directivities. This holds within about 2 dB beyond 0.75 m (estimate from the mouth-to-pendant offset). The received tone amplitude is therefore an analog prediction of the target's direct level at the ear, attenuated for talkers the listener is not facing. The ear unit never plays the ultrasonic signal. It uses it as the numerator of a per-band gain applied to its own microphone signal.

**Beacon.** The beacon is a noise-rejecting electret or MEMS microphone, a microcontroller of about $0.30, and an open-type 40 kHz piezo emitter with a roughly 7–10 mm aperture (half-power beamwidth about 50–75°).
1. Filter the voice into eight bands with edges at 200, 400, 700, 1100, 1700, 2500, 3500, 5000 and 7000 Hz, using 4th-order IIR filters.
2. Rectify each band and low-pass at 100 Hz.
3. Subtract a running-minimum noise floor per band, so beacon-side ambient noise does not open the mask.
4. Synthesize ten tones spaced 400 Hz apart from 38.2 to 41.8 kHz by direct digital synthesis at 160 kS/s or more, through a 1-bit sigma-delta output that the resonant transducer filters. The eight inner tones carry the envelopes, and the two edge tones are constant-amplitude pilots.
5. Pre-equalize tone amplitudes from a stored table of the transducer's resonance curve.
6. Key emission by own-voice activity (analog comparator wake, attack 5 ms or less, hang 300–500 ms).
7. Add a pseudo-random comb offset of ±20–60 Hz chosen at power-up, so combs from different beacons add in power instead of beating coherently.

Total emission is capped at 90 dB SPL peak at 30 cm, which is about 1 mW electrical or less (estimate from typical transducer sensitivity).

**Ear unit.** An ultrasound-capable MEMS microphone sits at the throat of a moulded conical horn with a 12 mm mouth, facing forward on a behind-the-ear or temple housing. In the piston approximation the directivity index is 20·log10(πD/λ) ≈ 12.8 dB, the half-power beamwidth is about 42°, and the first null is near 61°. The head shadows rearward ultrasound almost completely.

The microphone output splits into two paths:
- **Audio path:** low-pass at 7 kHz, sampled at 16 kHz.
- **Ultrasonic path:** band-pass 37–43 kHz, sampled at 32 kHz on a second ADC channel, so the comb aliases to 6.2–9.8 kHz.

A microcontroller of about $1 with a 12-bit oversampled ADC runs the same eight-band filterbank on the audio path and ten Goertzel detectors on the ultrasonic path (2.5 ms window, 1.25 ms hop, mutually orthogonal at 400 Hz spacing). The pilots provide squelch, Doppler tracking and a linear estimate of channel tilt across the comb. A relative speed of 0.3 m/s shifts the comb by about 35 Hz, and the detector bins are re-centred accordingly.

**Mask.** Let T_k be the pilot-corrected tone amplitude, M_k the audio band envelope smoothed with the same 100 Hz low-pass, and C_k a calibration constant. Then

Ŝ_k = C_k · T_k
G_k = clamp[(Ŝ_k / M_k)^p, G_min, 1]

with p = 2 (Wiener-like), and G_min user-set from 0 dB down to a 12–18 dB cut by a "focus" control. The audio path is delayed 2.5 ms to align with the mask. Total latency is about 4–6 ms, frequency-dependent (design estimate). Residual mask lag is about 1.5 ms and is independent of distance, because key and voice co-propagate. When pilots fall below a 12 dB signal-to-noise ratio, G_k returns to 1 and the device is a plain amplifier. C_k self-trims: whenever pilots are strong and the mask sits near unity for seconds (quiet conditions), C_k is nudged so the median Ŝ_k/M_k equals 1.

**Collective behaviour.** All beacons share one channel with no identifiers, pairing or protocol. The air sums their combs, and each listener's horn weights the sum by head orientation, so the ultrasonic field is a shared, direction-readable map of who is speaking in which bands. A talker 45° off-axis arrives roughly 8–10 dB down (piston pattern) and is attenuated by about that much when p = 1, or pushed toward the G_min floor when p = 2. Ordinary conversational turn-taking, enforced by voice keying, serves as the multiple-access scheme. Mutual facing within a conversational group maximizes D_tx·D_rx, so groups self-select. Absorption of roughly 1.3 dB/m (estimate, humidity-dependent) and spreading confine each comb to a few metres. Each added pendant benefits every listener nearby.

**Self-fitting.** The target arrives through the user's own microphone path, and the mask removes much competing energy, so fitting reduces to two controls, level and spectral tilt. The user adjusts them while a pendant-wearing companion talks, in the manner of the "Goldilocks" self-adjustment approach of Boothroyd and Mackersie (2017). The beacon is used here only as a repeatable speech source.

**Optional embodiment.** Square-root companding of tone amplitudes extends dynamic range, with pilots as the expansion reference. The risk is that multipath errors are doubled in decibels on expansion.

## Physics & Logical Feasibility
**Link budget (estimates).** A 75 dB SPL tone peak at 30 cm becomes about 59 dB SPL at 1.5 m (14 dB spreading plus about 1.6 dB absorption). Assuming a microphone noise density of 0 dB SPL/√Hz or better at 40 kHz, the noise in a 400 Hz bin is about 26 dB SPL. That leaves over 30 dB of mask dynamic range before any horn gain, and a usable range of roughly 3–4 m.

**Bandwidth.** The comb spans 3.6 kHz. Search results report about 4 kHz of −6 dB bandwidth for 40 kHz transducers, so commodity parts suffice, where audio FM would need about 12 kHz.

**Directivity.** It follows from diffraction: λ = 8.6 mm at 40 kHz against 34 cm at 1 kHz.

**Assumptions.**
- Voice-band sound exceeding ultrasonic reverberation makes the mask under-predict reverberant target energy, which gives mild dereverberation.
- A single strong reflection, such as a tabletop, can notch individual tones. The linear pilot correction removes only a tilt, so an in-band notch is merely bounded by the gain limits.
- Mask depth cannot exceed the beacon's own close-talk signal-to-noise advantage, about 15 dB.

## Implementation Readiness & Key Constraints
A prototype needs only development boards, ultrasound-capable MEMS microphones, 40 kHz transducers, 3D-printed horns and a 192 kS/s audio interface for measurement. Estimated outlay is $3,000–4,000, under the $10,000 ceiling.

**Roadmap.**
1. Months 0–3: bench-verify the tone-to-voice level proportionality against distance and angle.
2. Months 3–6: real-time firmware and latency measurement.
3. Months 6–12: speech-in-noise testing with hearing-impaired volunteers under ethics approval.
4. Months 12–24: publish an open comb specification (tone plan, κ, level cap) so independently built units interoperate.

**Constraints.** These are estimates: about 3–4 mA ear-unit draw (roughly 25 h on a 100 mAh cell) and about 70 h of talk time for a coin-cell beacon. Other constraints are 12-bit ADC dynamic range, horn colouration of audio above 4 kHz (a second audio microphone is the remedy), and clothing occluding the pendant.

## Utility & Purpose
The device targets the main complaint of people with hearing loss, following one voice in noise, in settings where audiologists and premium aids are absent. A health worker, teacher, shopkeeper or family member wears a pendant costing about $2, and the listener's $5–8 ear unit (bill-of-materials estimates) then favours whichever pendant-wearer the listener faces. Timbre, lip-sync and localization cues are preserved because the sound heard is the real acoustic signal. Talkers without a beacon remain audible at the floor gain. Immediate uses are clinics, classrooms, markets, places of worship, household conversation and elder care.

## Potential Applications & Impact
Beyond hearing loss, the same comb can:
- tag any desired source (a television, a public-address loudspeaker, a service counter) so that listeners' devices favour it;
- support auditory-processing difficulties and language learners in noisy classrooms;
- give hearing-protection earmuffs a way to pass a co-worker's speech.

As an enabling technology it defines a new, minimal interface: sources publish their own clean envelopes acoustically, and receivers read them by orientation. Premium hearing aids could use the comb as a target-presence and level prior for beamformers and neural enhancers, cutting their compute. Researchers gain a cheap physical oracle-mask testbed for studying how coarse, delayed or erroneous masks affect intelligibility in real rooms.

## Market/Adoption Feasibility (If Applicable)
All parts are commodity items made in volume for parking sensors, phones and toys. No radio certification, codec royalty or app is needed. The main barrier is the two-sided requirement that talkers wear beacons. Mitigations are bundling two pendants with each ear unit, seeding institutions (clinics, schools) first, and the positive externality that each pendant serves every listener nearby. An open specification allows any manufacturer to build either side. Regulatory paths exist through self-fitting and over-the-counter hearing-aid categories where available, or sale as a personal sound amplifier elsewhere.

## Risk & Counterarguments
- **Uncertain benefit:** an eight-band, 100 Hz-rate mask is much coarser than the masks in laboratory ideal-mask studies, and its benefit is unmeasured.
- **Limited coverage:** only beaconed talkers are enhanced.
- **Multipath and Doppler:** multipath fades, Doppler during walking, and interference from 40 kHz rangefinders or pest repellers may corrupt masks. Gain clamps bound the damage.
- **Animal audibility:** dogs, cats and bats hear 40 kHz, so a voice-keyed 90 dB SPL source may disturb them.
- **Human exposure:** levels must be verified against ultrasound guidelines. The recalled 1984 IRPA/INIRC public limit is about 100 dB SPL for bands at or above 25 kHz, and this needs confirming.
- **Privacy:** band envelopes are vocoder-intelligible, so the comb is no more private than the voice itself.
- **Fitting:** two-control self-fitting may under-serve severe or steeply sloping losses.

## Open Questions & Future Research Directions
- What band count, envelope rate and exponent p maximize intelligibility per hertz of comb bandwidth?
- Can dual-ear units exploit interaural tone differences for sharper selection or diversity against fades?
- Would a 60 kHz plan reduce animal audibility at acceptable absorption?
- Can the listener-side unit estimate noise between a beacon's keyed bursts to refine the mask?
- How should the standard encode κ so that pendants worn at different distances from the mouth stay calibrated?
- Could in-ear own-voice pickup replace the pendant microphone?
- Field studies should measure acceptance among pendant wearers and long-term use in low-resource settings.

## Novelty Threshold Justification
**Medium Novelty.** The first formulation, FM voice on ultrasound with capture-based selection, was abandoned after search. US 8,218,785 (https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8218785) already pairs narrow-angle receivers with FM capture over infrared, and US 5,539,705 and US 6,363,139 disclose ultrasonic speech links. The retained concept differs in three ways:
- it transmits only band envelopes as a narrowband tone comb;
- it uses the received tone amplitude as a propagation-matched predictor of target level at the ear;
- it transfers ultrasonic-aperture directivity onto an audio-band ratio mask over the listener's own microphone signal.

The final formulation was not separately searched because the three-search cap was spent on the first one. Its novelty rests on recall and those results.

## References & Prior Art Checks
**Found by search**
- [US 8,218,785, Conversation assistant for noisy environments](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8218785)
- [US 5,539,705, Ultrasonic speech translator and communications system](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5539705)
- [US 6,363,139, Omnidirectional ultrasonic communication system](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6363139)
- [WO2014043543A1, Personal audio system and method](https://patents.google.com/patent/WO2014043543A1/en)
- [US 9,654,229, Parametric transducer microphone system](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9654229)
- [Ultrasound communication using microphone-circuit nonlinearity (ACM)](https://dl.acm.org/doi/10.1145/3631120)
- [Indoors data communications using airborne ultrasound](https://www.researchgate.net/publication/224612565_Indoors_data_communications_using_airborne_ultrasound)

**From recall (not verified by search)**
- Wang et al., JASA 2009, ideal binary masking.
- Veluri et al., CHI 2024, "Look Once to Hear".
- Boothroyd and Mackersie, 2017, "Goldilocks" self-fitting.

**Prior art searched:**
1. "airborne ultrasonic carrier frequency-modulated speech transmission to hearing aid remote microphone ultrasound receiver directional talker selection". Used: US 5,539,705, US 6,363,139, US 9,654,229 and the ACM paper.
2. "patent hearing assistance system wearable transmitter emits talker voice modulated on ultrasonic carrier through air, ear-worn receiver demodulates, head direction selects speaker". Used: WO2014043543A1.
3. "FM capture effect co-channel airborne ultrasound 40 kHz voice link multiple transmitters strongest signal selection in-air ultrasonic communication speech". Used: US 8,218,785 and the airborne-ultrasound data-link paper.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ultrasonic-envelope-comb-beacons-for-head-steered-talker-isolation-in-low-cost-hearing-devices)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ultrasonic-envelope-comb-beacons-for-head-steered-talker-isolation-in-low-cost-hearing-devices)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ultrasonic-envelope-comb-beacons-for-head-steered-talker-isolation-in-low-cost-hearing-devices)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Ultrasonic-Envelope-Comb-Beacons-for-Head-Steered-Talker-Isolation-in-Low-Cost-Hearing-Devices.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Ultrasonic-Envelope-Comb-Beacons-for-Head-Steered-Talker-Isolation-in-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Ultrasonic-Envelope-Comb-Beacons-for-Head-Steered-Talker-Isolation-i.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/wg-7Pu5VOPiz9ER6zDFSBt7Z5v3TKnAYHaPmPKXGMHM)
- [View Implementation Guide on Arweave](https://arweave.net/5QezJxpZDui0OWQguv7JIF_-g8XHmUQzbTCopkhBbok)

**Suggested Citation:**
> Unpatentable.org (2026). *Ultrasonic Envelope Comb Beacons for Head-Steered Talker Isolation in Low-Cost Hearing Devices.* Defensive Publication Series.
> https://unpatentable.org/innovation/ultrasonic-envelope-comb-beacons-for-head-steered-talker-isolation-in-low-cost-hearing-devices

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Sensory Augmentation",
  "published": "2026-11-28",
  "arweave_main_tx": "wg-7Pu5VOPiz9ER6zDFSBt7Z5v3TKnAYHaPmPKXGMHM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "5QezJxpZDui0OWQguv7JIF_-g8XHmUQzbTCopkhBbok",
  "value_unlocked": "$45B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
