# Meeting Minutes Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RohitMetya/meeting-minutes-generator/blob/main/meeting_minutes.ipynb)

Turn a meeting audio recording into structured meeting minutes: summary, discussion points, takeaways and action items with owners.

```
audio (.mp3) ──► Whisper (speech-to-text) ──► transcript ──► LLM (Llama 3.2 / GPT) ──► minutes (.md)
```

![Gradio app: upload a meeting recording and get the minutes](assets/gradio_app.png)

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

## Sample output

Input: a Denver City Council meeting extract from the [MeetingBank](https://huggingface.co/datasets/huuuyeah/meetingbank) dataset.
Models: **fully open source**: Whisper `medium.en` for transcription, **Llama 3.2 3B Instruct (4-bit)** for the minutes, on a free Colab T4.

<details open>
<summary><b>Generated minutes</b> (unedited model output)</summary>

> ### Denver City Council Meeting Minutes
>
> **Date:** Monday, October 9th
> **Location:** Denver City Council Chambers
> **Attendees:**
> - Council Members: Black, Clark, Espinosa, Flynn, Gilmore, Cashman, Lopez, Ortega, Sussman, and Martella
> - Madam Secretary
> - Councilman Lopez
> - Councilman Clark
>
> **Summary:**
> The Denver City Council met to discuss and approve Proclamation 1127, an observance of the annual Indigenous Peoples Day in the City and County of Denver. The proclamation recognizes the cultural and foundational contributions of Indigenous people to Denver's history, past, present, future, and continues to promote education about these contributions.
>
> **Discussion Points:**
> - The importance of recognizing Indigenous Peoples Day and the cultural contributions of Indigenous people to Denver's history
> - The significance of the confluence of the South Platte River and Cherry Creek in Denver's history and the city's development
> - The need for inclusivity and respecting all, including those who have been silenced or whose history has not been told
> - The celebration of Indigenous Peoples Day as a way to promote education and awareness about Indigenous contributions to the city
>
> **Takeaways:**
> - The proclamation recognizes the cultural and foundational contributions of Indigenous people to Denver's history
> - The city's development is built upon the ancestral homelands of numerous Indigenous tribes
> - Indigenous Peoples Day is celebrated as a way to promote education and awareness about Indigenous contributions to the city
>
> **Action Items:**
> - Councilman Lopez to present the proclamation and artwork to the public
> - Councilman Lopez to thank the artist and the Native American community for their contributions to the city
> - Councilman Martella to be added as a co-sponsor of the proclamation
> - Councilwoman Ortega to express solidarity with the resistance in protecting public lands
> - Councilwoman Kniech to thank the artist for their beautiful and moving logo

</details>

### Same meeting, OpenAI for the minutes (`USE_OPENAI_MINUTES = True`)

<details>
<summary><b>Generated minutes, excerpt</b> (full output is about 3 pages)</summary>

> **Date:** Monday, October 9, 2017
> **Location:** Denver City Council Chambers
> **Attendees:** Council members Black, Clark, Espinosa, Flynn, Gilmore, Cashman, Kenich, Lopez, New, Ortega, Sussman, and Mr. President. Total present: 11 members (quorum achieved)
>
> **Discussion points (excerpt)**
> - **Indigenous Peoples' Day Proclamation:** recognizes the tribes whose ancestral lands Denver is built on, including the Southern Ute, Ute Mountain Ute, Arapaho and Cheyenne peoples.
> - **Councilman Lopez:** describes the day as a "day on" to address challenges such as poverty, housing and access to services.
> - **Community event:** Councilman Clark invited the public to the first Halloween parade on Broadway, October 21, 2017, at 6 p.m.
>
> **Action items**
>
> | Action item | Owner | Notes |
> |---|---|---|
> | Transmit copies of the proclamation to the Denver American Indian Commission, Denver Public Schools and the Colorado Commission on Indian Affairs | Denver City Clerk | As mandated in the proclamation |
> | Promote Confluence Week and support Indigenous-led events | Denver City Council and community partners | Ongoing collaboration |
> | Support efforts to address Indigenous community challenges (poverty, housing, services) | Denver City Council | Implied in Councilman Lopez's remarks; no specific plan stated |
> | Encourage public participation in the Broadway Halloween Parade on Oct 21 | Councilman Clark | Event planned, public invited |
>
> *Minutes prepared by: Not stated*

</details>

### Open source vs OpenAI

| | Llama 3.2 3B (4-bit, free T4) | OpenAI chat model (API) |
|---|---|---|
| **Date** | "Monday, October 9th" | "Monday, October 9, 2017" |
| **Attendees** | Names repeated in the list | Clean list, with quorum noted |
| **Discussion points** | 4 general points | Grouped by topic and speaker, with specifics (tribes, dates, times) |
| **Action items** | Mostly thanks or statements, not tasks | Real tasks in an owner/notes table, with implied items flagged as such |
| **Missing info** | Not flagged | Writes "Not stated", following the grounding instruction |
| **Cost and privacy** | Free; audio and text stay in your Colab | Paid per token; transcript is sent to OpenAI |

### Observations

- The open-source pipeline correctly captured the date, location, attendees and the main motion (Proclamation 1127) with no API cost.
- A 3B model sometimes lists statements or thanks as "action items", and the attendee list can repeat names. The OpenAI model produced much more structured minutes and followed the prompt's "Not stated" rule. **The trade-off is quality vs cost and privacy.**
- Output varies between runs, because Llama's default generation settings use sampling (temperature). The screenshot above and the Llama sample are from two different runs.
- Proper names can differ between runs ("Kniech" vs "Kenich"), so check names against the recording before sharing the minutes.

## Credits

Built as the Week 3 project of Ed Donner's *LLM Engineering* course, extended with open-source/API switches, the output fixes, memory management and a Gradio UI.
