# Audio & Post-Production Pipeline

## Per-Clip Environmental Audio Rules
- **No Embedded Music:** Every video generation prompt explicitly enforces `environmental audio only, no background music` so audio never restarts abruptly across hard cuts.
- **Room Tone & Foley:**
  - Shot 01: Dying theater applause, faint microphone hum, clear spoken voice.
  - Shot 02 (Planned): Quiet attentive theater room tone, clear spoken voice.
  - Shot 03: Faint audience chuckle and murmur, quiet theater room tone, clear spoken voice.
  - Shot 04: Swelling theater applause and cheers, camera shutter clicks, no dialogue.

## Standalone Closing Visual & Separate Soundtrack Specification
- **Zero-Editing Mode:** Clips can be concatenated directly with native `Hard Cut` transitions using only their embedded environmental audio.
- **Optional Post-Production Layer:** If assembling in an NLE (e.g., iMovie), add a single unified instrumental track underneath (e.g., warm orchestral swell or understated jazz piano) ducked by -12 dB during dialogue (Shots 01-03), rising during Shot 04 applause, with a 1.0-1.5 second audio fade-out at the end.
