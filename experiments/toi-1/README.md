# toi-1: Do photos stay with the right requests?

**Page:** https://aiwithdanny.net/#toi-1 · **Notebook:** [toi-1.ipynb](toi-1.ipynb)

## Question
Does dropping request IDs make Tool Image Order's photo-order test fail at least 10 percentage points more often than keeping them?

## Result
Yes, by a wide margin. With request IDs kept, all 1,232 cases passed. With IDs dropped (matching by arrival order), 616 passed. Every one of the 616 passes had a file name beside the picture; picture-only, 0 of 616 passed. The gap is 100 points in each of the three picture-only groups (2, 3 and 4 pictures).

## How we tested it
We ran Yuhang Zang's Tool Image Order suite (v0.1.0) on all 1,232 possible mixes of 2, 3 and 4 pictures arriving out of order (1,152 with four pictures, 72 with three, 8 with two). Two stand-in settings that ship with the suite were compared. No AI model was used. Results are in `results/`.

## Limits
- The test uses four plain colour squares and two settings built to behave in one fixed way, so the clear result was by design.
- It says nothing about real photos or about any real assistant.
- The 1,232 cases are every possible mix, not a sample.

## Data and licences
- Tool Image Order code and dataset by Yuhang Zang (dataset on Hugging Face): Apache 2.0.
- Our code in this repository: MIT.
