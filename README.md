# REOS — build a real-estate lead calling ai bot which works perfectly in hindi, handles all inbound and outb

build a real-estate lead calling ai bot which works perfectly in hindi, handles all inbound and outbound calls. RAJYA ventures, project reos

## Built By
Chanakya OS — Vishwakarma Agent
Generated: 2026-03-09 00:52

## Tech Stack
Python (Flask/FastAPI), Twilio, Google Cloud Speech-to-Text, Google Cloud Text-to-Speech, PostgreSQL, React/Vue/Svelte (for Admin UI)

## Tasks
- Backend & Twilio Integration: Set up a basic backend server (e.g., Flask/FastAPI). Integrate Twilio for making outbound calls and handling call events (answer, hangup, speech input).
- Hindi STT/TTS API Integration: Integrate Google Cloud Speech-to-Text for Hindi audio transcription and Google Cloud Text-to-Speech for generating Hindi audio responses.
- Outbound Call Script & Flow: Implement the initial outbound call script logic. This includes playing the initial greeting and the first qualification question in Hindi using TTS.
- Basic Hindi Intent Detection: Develop a simple keyword/phrase-based logic to detect 'interested' or 'not interested' from transcribed Hindi speech for the specific property type.
- Dynamic Hindi Follow-up & Closing: Based on detected intent, generate and play appropriate follow-up questions or closing statements in Hindi using TTS.
- Lead Qualification State Management: Implement a state machine or simple flow logic to guide the conversation through 2-3 qualification questions and determine the final lead interest status.
- Human Agent Handover Logic: Implement the logic to identify when a human agent handover is required (e.g., complex query, specific keywords). Use Twilio's transfer/conference features to connect the lead to a pre-configured agent number.
- Database Schema & Call Data Logging: Design and implement a PostgreSQL database schema for leads, call logs (start/end time, duration, status, qualification outcome), and full call transcriptions.
