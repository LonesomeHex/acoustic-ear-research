# Acoustic Ear — Public Results Notes

Last updated: December 21, 2026.

The September baseline notes are retained below. [December development update](#december-2026--ae35w-incremental-replay) is separate from those controlled baseline scores.

This file is a public, sanitized summary of measured project evidence. Raw recordings, private development paths, restricted data, credentials, and internal machine artifacts are intentionally omitted.

## Evaluation rule

The frozen scorer uses one-to-one exact-MIDI matching with a 0.10-second onset tolerance. Reference offsets are not scored. These settings are preserved across the results below.

**Important limitation:** attack onsets were human-reviewed, but performed pitches were not independently verified. Metrics are therefore conditional on the intended pitch labels used by the controlled recording protocol.

## Experiment 001 — first real-microphone baseline

Reference setup: Martin D-18, Samson Meteor USB microphone, stock Basic Pitch 0.4.0.

- 6 reviewed reference attacks
- 26 predicted events
- 3 matches
- 3 misses
- 23 unmatched predictions
- precision: 0.115385
- recall: 0.500000
- F1: 0.187500
- mean absolute matched onset error: 12.07 ms

This is a deliberately preserved baseline. No thresholds or labels were changed to improve the result.

## Experiment 002 — five-take repeatability

Five complete takes were scored; one partial take was preserved and excluded rather than silently replaced.

Across the five scored takes:

- 31 reviewed reference attacks
- 117 predictions
- 31 matches
- 0 misses
- 86 unmatched predictions
- precision: 0.265
- recall: 1.000
- F1: 0.419
- mean absolute onset error: 5.4 ms

This prompted open-string test is not evidence of accuracy on natural music.

## Repeated unmatched-prediction pattern

Across the five repeatability takes:

- MIDI 32 / G♯1 appeared unmatched 37 times
- it appeared in all five takes
- 24 of those G♯1 events occurred completely before the first reviewed guitar attack
- 27 unmatched events of any pitch occurred before the first reviewed attack
- extra E4 and G4 predictions also recurred

This localizes a repeatable mismatch but does **not** establish its acoustic or model cause.

The next controlled experiment separates room-only sound, instrument handling with damped strings, damped/free E2 and G3 conditions, and isolated high E4 before any model threshold or architecture is changed.

## Single-WAV transcription workflow

A real 25-second repeatability WAV completed the normal Acoustic Ear transcription path and produced:

- JSON report
- note-event CSV
- MIDI transcription

For that WAV, the normal Basic Pitch CLI produced the same 22 MIDI/onset/offset event records as the archived CUDA inference result. The ordinary CLI selected ONNX Runtime's CPU provider, so this observation is not a CPU/GPU speed comparison.

Scored against that take's reviewed reference:

- 6 matches
- 0 misses
- 16 unmatched predictions
- F1: 0.428571

This establishes a working single-file transcription workflow, not general transcription accuracy.

## Engineering support

The project also includes:

- dataset provenance and integrity checks
- immutable experiment outputs and hashes
- a guided local research recorder
- a local chromatic/browser tuner
- frozen scoring rules
- planned controlled experiments for tempo, dynamics, sustain/muting, monophonic music, flatpicking, polyphony, techniques, recording robustness, model comparison, controlled adaptation, and held-out acceptance

## What is not claimed

At the September checkpoint, Acoustic Ear did not claim:

- state-of-the-art transcription
- reliable transcription of natural songs
- verified pitch-label accuracy for the current open-string experiments
- a known cause for the recurring G♯1/E4/G4 unmatched predictions
- model superiority
- a CPU/GPU speedup
- completed training or fine-tuning

The purpose of preserving these early results is to make later improvements auditable rather than impressive-looking.


## December 2026 — AE35W incremental replay

The following are reported local development measurements from the AE35W research handoff. Full run artifacts and recordings remain private; the public summary has not independently reproduced these measurements. No model was promoted into the application.

### Research question

Can ordinary microphone audio be processed incrementally, while preserving sufficient accuracy to provide meaningful musical feedback? A controlled replay tests the processing pipeline, not the entire physical microphone-to-display path.

### Incremental processing

- 10 ms audio intervals; 47,498 intervals tested per mode.
- Zero reported missed processing deadlines; typical processing time 0.64–0.74 ms, maximum 2.68 ms.
- 39/39 recording/mode comparisons succeeded, running on CPU without additional GPU training.
- Actual physical microphone-to-screen latency remains unmeasured.

### Same-recording development comparison

| System | Note F1 | Complete chords | False detections/min | Median software feedback |
|---|---:|---:|---:|---:|
| Historical v3.4 offline | 87.85% | 59.82% | 16.29 | Offline |
| Previous raw model | 65.29% | 13.29% | 6.53 | 99 ms |
| Causal adaptive | 70.36% | 27.69% | 52.58 | 41 ms |
| Buffered adaptive | 71.89% | 21.35% | 15.20 | 98 ms |
| Extended buffering | 72.42% | 22.86% | 17.01 | 138 ms |
| Adaptive offline | 72.93% | 23.46% | 17.77 | Offline |

F1 is note-event precision/recall balance, not complete-song accuracy. All three adaptive seeds failed their advancement criteria. v3.4 remains the stronger offline reference on these recordings. Both model families had training exposure to the recording population; the comparison does not establish independent generalization or commercial readiness. Additional buffering produced limited gains. The development results are not directly comparable with the September open-string tests.

### Score alignment exploration

A hidden-note alignment test using two independently authored arrangements of Greensleeves and a real classical performance supported 44/70 hidden notes with the correct melody, 6/70 with a reversed melody and 17/70 with a rotated melody. Constructed timing and pitch errors were also tested; the study reports 10/12 intended matches. Accompaniment alignment is unreliable, and coincidental pitch matches remain a risk. No automatic grading or new training labels were approved.

### Proposed next investigation — AE35X

Two-stage interactive feedback: provisionally acknowledge acoustic attacks, then confirm pitch and musical validity as more evidence becomes available. Assess actual performance against independently maintained score expectations, rather than allowing expected notes to influence confirmations. Measure provisional and final feedback latency, incorrect confirmations, missed notes and corrections. This is a proposed research prototype, not an implemented live demonstration.

### Academic boundaries

The work is independently student-directed with AI-assisted implementation and analysis. No institutional endorsement or peer-reviewed publication is claimed. The research handoff reports 176 existing tests passed, two expected failures, 11 new regression tests passed, and 90 files sealed and rechecked; the legacy task registry does not recognize AE35W. These software checks do not demonstrate musical accuracy. Independent evaluation, annotation quality, licensing and performer/room diversity remain open requirements. No recordings or weights are provided in this public repository.
