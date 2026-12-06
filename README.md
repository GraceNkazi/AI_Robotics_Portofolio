# Voice Interaction and Speech Processing

## Overview
Builds a bidirectional voice interface for the robot—capturing spoken audio, converting speech to text STT, ASR, mapping commands or conversational responses to physical robot actions and LED states, and speaking replies aloud via Text-to-Speech (TTS).

## Key Topics Covered
* **Audio Capture and Wake-Word Detection:** Configuring onboard microphone, speaker hardware, managing listening states with visual LED cues, e.g., ready, processing, speaking, and gating active recording behind a wake word or trigger.
* **Speech-to-Text STT, ASR:** Transcribing spoken commands locally (e.g., Vosk) or via speech APIs while handling background noise, audio sampling rates, and recognition errors.
* **Intent Routing and Expressive TTS Output:** Parsing recognized text into direct motion/safety commands such as stop, sit, nod, or walk, or conversational replies synthesized with TTS, e.g., Piper, eSpeak, or cloud TTS, alongside synchronized gestures.
