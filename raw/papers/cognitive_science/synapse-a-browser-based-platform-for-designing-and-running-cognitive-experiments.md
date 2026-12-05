---
title: "SYNAPSE: a browser-based platform for designing and running cognitive experiments in indoor-environment research"
authors: "Puneet Tomar"
year: 2026
citations: 0
paper_type: "primary"
domain: "cognitive_science"
fetched: "2026-12-06T06:00:43.790261"
arxiv_id: "http://arxiv.org/abs/2612.03842v1"
source_api: "arxiv"
categories: "cs.HC, cs.SE"
---

# SYNAPSE: a browser-based platform for designing and running cognitive experiments in indoor-environment research

**著者**: Puneet Tomar
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 認知科学

## Abstract

Studies of how indoor environments affect occupants combine cognitive tasks and questionnaires with environmental and physiological measurements, in climate chambers as well as in field laboratories and offices. General-purpose experiment software can implement each part of such a session, but the session-level logic must be programmed anew for every study: the sequence of tasks and questionnaires, display and sound that change with the environmental condition, and a time-stamped record of every step for alignment with sensor data. SYNAPSE is an open-source platform that packages this logic in the web browser, as a single-page application in plain JavaScript modules with no build step, server or runtime dependencies. Sessions are declarative JSON protocols, built without programming from messages, rest baselines, questionnaires and nine cognitive-task paradigms of four types (n-back, Stroop, flanker and visual judgement). Conditions entered at the start of a session select the screen theme and the soundscape of each step and are stored with every trial; trial lists come from a recorded random seed; each session is exported as tidy CSV tables with a JSON record of protocol, seed and software version. The platform ships the 15-step session of the SYNAPSE study on warm and cool LED lighting and urban soundscapes. A check of the trial generators over 10,000 seeds found no rule violation; substitutes for the non-redistributable soundscapes match the per-channel 1/3-octave band levels of the recordings within 2.3 dB but not the correlation between channels; and end-to-end tests pass in Chromium, Firefox and WebKit. Alignment with other recordings relies on the computer clock, and stimulus timing has not been validated with external hardware, which limits use for millisecond-level measurements.
