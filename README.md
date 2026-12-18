# speech-decoding-ucla-24

Speech decoding from intracranial recordings (UCLA, 2024). Linguae-NeuroAI team, LSCP, ENS Paris.

## Contents

- `live_decoder_standalone.html`: self-contained demo of the live speech decoder for patient 567.
  Open the live demo link below (or download the file and open it in a browser), then press play.

## The demo

Three minutes of the movie (block 6, 26:20 to 29:20), held out from training
(the classifier was trained on blocks 1, 3, 5 and 7).

- Red curve: the decoder's probability that speech is present, computed from the high gamma
  of 90 intracranial channels, in a 1-second window centred on each moment (one value every 20 ms).
- Blue bars: transcript words, aligned to the sound.
- Green shading: decoder says speech (probability above 0.5).
- Bottom strip: the whole segment; click to jump.

## Live demo

https://linguae-neuroai.github.io/speech-decoding-ucla-24/live_decoder_standalone.html

## Data note

The HTML embeds the movie audio for this segment, the word-level transcript and decoder
outputs derived from patient recordings.
