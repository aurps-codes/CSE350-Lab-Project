# CSE350-Lab-Project

# Analog → Digital → Analog Signal Reconstruction (Project Idea-01 of CSE350)

A 3-bit signal record-and-replay system built with discrete ICs. An Arduino Uno is used **only as memory**.

**How it works**
1. A 3-bit flash ADC (2 × LM324 comparators, 74LS148 encoder, 8 × 10 kΩ ladder) turns the input (0–5 V, ~100 Hz) into a 3-bit code.
2. The Arduino stores 16 samples (one every 625 µs, one full 100 Hz cycle). A switch selects Record or Playback.
3. A binary-weighted DAC (UA741 inverting summing amplifier, 10 kΩ / 5 kΩ / 2.5 kΩ in, 1 kΩ feedback) rebuilds the signal as an 8-step staircase.

**Equipment:** M21-7000 trainer board (+5 V, +8 V and −8 V supplies), signal generator (input), oscilloscope (output), Arduino Uno over USB.

**Pins:** D2–D4 ← ADC bits, D5–D7 → DAC, D8 ← Record/Playback switch (open = Record, to GND = Playback).

**Run:** open `CSE350_memory_arduino.ino` in the Arduino IDE, select *Arduino Uno*, and upload.

The Arduino uses only `digitalRead` and `digitalWrite`. It does not use `analogRead` or `analogWrite`.
