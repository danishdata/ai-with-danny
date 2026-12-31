# Do photos stay with the right requests?

**Does dropping request IDs make a photo-order test fail at least 10 percentage points more often than keeping them?**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danishdata/ai-with-danny/blob/main/experiments/toi-1/toi-1.ipynb) · [Read the full write-up](https://aiwithdanny.net/#toi-1)

![Result card: with request IDs kept, 1,232 of 1,232 cases passed; with IDs dropped, 616 of 1,232 passed, and 0 of 616 picture-only cases](results/answer.png)

## Result

**Yes. Dropping the IDs failed every picture-only case, a gap of 100 points, far above the 10 we asked for.**

| | IDs kept | IDs dropped |
|---|---|---|
| Cases passed (of 1,232) | 1,232 | 616 |
| Picture only (616 cases) | 100% | 0% |
| With a file name beside the picture (616 cases) | 100% | 100% |
| Picture-only groups without a collision (of 32) | 100% | 0% |

When pictures come back in a different order, matching them by request ID keeps each one with its request. Matching by arrival order does not, unless a file name sits beside the picture. The file name hid every mix-up.

## How we tested it

- We ran Yuhang Zang's Tool Image Order suite (version 0.1.0).
- We used all 1,232 possible mixes of 2, 3 and 4 pictures (1,152 with four, 72 with three, 8 with two).
- We compared the two stand-in settings that come with the suite: IDs kept and IDs dropped.
- No AI model was used. It runs on any computer in seconds.

## What this test can't tell us

- It uses four plain colour squares, so it says nothing about real photos.
- Both settings are built to behave in one fixed way, so the clear result was by design.
- It does not test any real assistant.
- The 1,232 cases are every possible mix, not a sample.

## In this folder

| Path | What it is |
|---|---|
| [`toi-1.ipynb`](toi-1.ipynb) | The notebook that runs the test |
| [`data/`](data) | The 1,232 test cases and their structure |
| [`results/`](results) | Saved results, the result card and the chart |

## Data and credits

- Tool Image Order suite and dataset by Yuhang Zang (dataset on Hugging Face): Apache 2.0.
- Our code in this repository: MIT.
