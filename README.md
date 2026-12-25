# Mein Kahan Hoon (میں کہاں ہوں)
Urdu location finder that shows nearby landmarks and reads them aloud.

## Features
- Your location on a map, shareable on WhatsApp
- Nearby landmarks from OpenStreetMap
- Destination search across Pakistan (OpenStreetMap Nominatim) with road distance, estimated time and route
- Searchable list of Peshawar areas recorded in OpenStreetMap
- Accepts Google Maps coordinates or full links as the destination
- Gemini writes a short Urdu description; gTTS reads it aloud
- Speak the destination in Urdu or Pashto (Gemini); optional written Pashto description and hear the distance and time (gTTS)
- Tourist mode: nearby sights and hotels, and a "show the driver" card in Urdu and Pashto
- Estimated fare from road distance, using editable example rates
- Spoken route steps in Urdu or Pashto (Gemini TTS)
- One-tap turn-by-turn navigation through Google Maps
- Basic in-app live turn prompts in Urdu or Pashto (no automatic rerouting)
- Wrong-way alert in Urdu or Pashto when the phone leaves the route
- Ask a question by voice in Urdu or Pashto and hear the answer

## Run
1. `pip install -r requirements.txt`
2. Add `GEMINI_API_KEY = "your-key"` to `.streamlit/secrets.toml` (never commit it)
3. `streamlit run app.py`

## Limits
Driving time excludes live traffic; route safety is not assessed. Turn-by-turn navigation is handled by Google Maps. Landmarks depend on OpenStreetMap coverage.
Your coordinates are sent to OpenStreetMap's Overpass service to find landmarks.
