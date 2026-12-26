# Speech AI

A university project: a small talking chatbot for a robot, written in Python.
It listens through the microphone, turns speech into text with Google speech
recognition, picks an answer with a [ChatterBot](https://github.com/gunthercox/ChatterBot)
model trained on custom corpora, and speaks the answer back with gTTS.

## What's in it

| Path | What |
| --- | --- |
| `speech_ai.py` | The assistant: listen, recognise, answer, speak |
| `corpus/` | Training conversations for ChatterBot (robot small talk, maths words) |
| `corpus_parser/` | Turns a plain text (War and Peace) into a ChatterBot corpus |
| `Experiments/` | Small scripts: repeat what you said, terminal chat |

## Run it

```bash
pip install SpeechRecognition gTTS pygame chatterbot pyaudio
python speech_ai.py
```

Needs a microphone, speakers and an internet connection (speech recognition
and gTTS are online services).

This is an old study project and does not reflect current work.
