# ringtone-generator - Stable Audio ringtone / music / sound generator

Generates an mp3 from a text prompt using Stable Audio, then auto-trims
silence with ffmpeg. Use this skill for ANY ringtone / short music /
sound-effect generation task. Do NOT write new code for these tasks.

## EXACT commands (run as-is, only change the option values)

cd "__WORKSPACE__"
node ringtone_generator.js -p "<text prompt of the sound>" -d <seconds> -o <output>.mp3

Options:
- -p / --prompt: description of the sound (e.g. "soft acoustic marimba ringtone")
- -d / --duration: length in seconds (default 6)
- -o / --output: output mp3 filename
- --trim-silence true|false (default true), --silence-threshold <dB> (default -45)
- --normalize: loudness normalization
- --token <bearer>: manual token (normally NOT needed - STABLE_AUDIO_TOKEN is already in env)

## Notes
- MUST run from "__WORKSPACE__" - node_modules (playwright, ffmpeg-static) live there.
- After generating, copy the mp3 to ~/.hermes/work/outputs/ so it is backed up:
  cp <output>.mp3 ~/.hermes/work/outputs/
- If the token is invalid the script auto-creates a temp account (can take a minute).
