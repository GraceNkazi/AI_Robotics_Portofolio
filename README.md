# LLM Agent Integration and Natural-Language Behavior

## Overview
Integrates a Large Language Model (LLM) as a high-level reasoning and behavior planner, translating open-ended natural language instructions and live sensor context into structured tool calls, physical robot actions, LED expressions, and spoken responses.

## Key Topics Covered
* **Structured Tool Calling and Action Grounding:** Exposing safe, discrete robot capabilities, poses, movement primitives, head gestures, LED states, sensor checks, and speech as typed functions and JSON schemas the LLM can invoke reliably.
* **Context, Memory and Multimodal Grounding:** Injecting live robot state, ultrasonic distance, IMU posture, vision detections, and recent conversation history into prompts so responses and plans stay grounded in the physical environment.
* **Guardrails, Latency and Fallback Safety:** Enforcing action validation, joint and speed clamping, API timeout fallbacks, and immediate local emergency-stop overrides outside the LLM loop; never commit API keys—use .env excluded by .gitignore.
