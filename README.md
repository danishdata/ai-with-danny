# AI with Danny

Hands-on experiments that put new AI claims to the test, by Danish Haroon.

**Website: [aiwithdanny.net](https://aiwithdanny.net)** · [LinkedIn](https://pk.linkedin.com/in/danishharoon)

## Experiments

| Experiment | Question | Result |
|---|---|---|
| [toi-1](experiments/toi-1) | Do photos stay with the right requests? | Dropping request IDs failed all 616 picture-only cases; keeping them passed all 1,232. |

## Running an experiment

Press **Colab** to open the notebook in your browser. There is nothing to install. Each notebook says at the top what it needs, such as a free API key or a GPU.

## Folder layout

```
experiments/<id>/
  README.md     the question, the result and its limits
  <id>.ipynb    the notebook
  data/         the test data, where it can be shared
  results/      the saved results
```

## Licence

The code in this repository is under the [MIT licence](LICENSE). Data, models and tools made by others keep their own licences, listed in each experiment's README. Some don't allow commercial use.
