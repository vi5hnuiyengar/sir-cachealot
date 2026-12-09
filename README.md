# Sir Cachealot

A knight's quest to make AI inference fast and cheap.

Code for the Sir Cachealot YouTube series. Each episode explains one idea about running AI models, from the chip up, and every number in the video can be checked with the code here.

## Episodes

| Episode | Notebook | Open in Colab |
|---|---|---|
| S1E1: Training vs. Inference | [sir_cachealot_s1e1.ipynb](sir_cachealot_s1e1.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vi5hnuiyengar/sir-cachealot/blob/main/sir_cachealot_s1e1.ipynb) |

## S1E1: Training vs. Inference

Why a $30,000 chip that can do the math for 60,000 words a second writes about 200, and why the 61st person can crash it.

The notebook covers:
- **The file:** 8 billion numbers at 2 bytes each is a 16 GB file.
- **book.py:** a tiny model that has to pass through every page to write one word.
- **The chip's numbers:** 200 words a second from memory vs. 62,500 from math, which is 0.32%, or 1 minute 32 seconds of an 8-hour day.
- **Batching:** timing 1, 4, 16 and 64 people at once.
- **The KV cache:** about 1 GB of notes per conversation, and the shelf that runs out at person 61.

It runs on Colab's free CPU in about a minute. Click **Runtime → Run all**. The last cell ends in an error on purpose.

## Running it locally

```
pip install torch
jupyter notebook sir_cachealot_s1e1.ipynb
```
