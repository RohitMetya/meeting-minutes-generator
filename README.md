# Meeting Minutes Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RohitMetya/meeting-minutes-generator/blob/main/meeting_minutes.ipynb)

Turn a meeting audio recording into structured meeting minutes: summary, discussion points, takeaways and action items with owners.

```
audio (.mp3) ──► Whisper (speech-to-text) ──► transcript ──► LLM (Llama 3.2 / GPT) ──► minutes (.md)
```

## Features

- **Two-model pipeline:** Whisper transcribes the audio, then an LLM writes the minutes
- **Open source or API:** each step runs either free on a Colab T4 GPU (Whisper medium, Llama 3.2 3B in 4-bit) or through the OpenAI API, chosen with one switch
- **Runs on a free GPU:** 4-bit quantization (bitsandbytes NF4), and GPU memory is freed between models
- **Grounded output:** the prompt tells the model to use only facts from the transcript and to write "Not stated" otherwise
- **Web UI:** a Gradio app to upload audio and get the minutes, with the transcript included
- Saves the minutes as Markdown to Google Drive

## Tech stack

Python · Hugging Face Transformers · Whisper · Llama 3.2 · bitsandbytes (4-bit quantization) · OpenAI API · Gradio · Google Colab

## How to run

1. Click **Open in Colab** above and select a **T4 GPU** runtime.
2. Add Colab secrets: `HF_TOKEN` (and `OPENAI_API_KEY` if you use the OpenAI options).
3. Accept Meta's terms for [Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct).
4. Put your audio on Google Drive at `MyDrive/llms/denver_extract.mp3`, or change `AUDIO_PATH`.
5. Set `USE_OPENAI_TRANSCRIBE` / `USE_OPENAI_MINUTES` in the Config cell and run all cells.

## Sample data

Denver City Council meeting extract from the [MeetingBank](https://huggingface.co/datasets/huuuyeah/meetingbank) dataset.

## Credits

Built as the Week 3 project of Ed Donner's *LLM Engineering* course, extended with open-source/API switches, the output fixes, memory management and a Gradio UI.
