# VADER-Italian-Sentiment

An Italian adaptation of [VADER](https://github.com/cjhutto/vaderSentiment) (Valence Aware Dictionary and sEntiment Reasoner), the lexicon- and rule-based sentiment analysis tool. It scores Italian text for polarity (positive / negative / neutral) and intensity, with no training data and no GPU required.

> Status: [[FILL: e.g. "research prototype, not validated against a public Italian benchmark" or "validated on X, F1 = Y"]]

## What is different from the original VADER

The original VADER is built for English. This version:

- adds an Italian sentiment lexicon (`Vader_lexicon_ita.txt`);
- modifies the rule-based engine (`vaderSentiment_ita.py`) for Italian: [[FILL: list what you actually changed, e.g. negations ("non", "mai", "nessuno"), intensifiers ("molto", "estremamente"), "ma" contrast handling, punctuation/capitalization rules, tokenization, accented characters]].

## Installation

```bash
git clone https://github.com/AndreaRussoAgid/VADER-Italian-Sentiment.git
cd VADER-Italian-Sentiment
```

Requires Python [[FILL: version]]. Dependencies: [[FILL: "none beyond the standard library" or the list, e.g. `pip install nltk`]].

## Quick start

```python
# [[CHECK: adjust the import and class name to match vaderSentiment_ita.py]]
from vaderSentiment_ita import SentimentIntensityAnalyzer

analyzer = SentimentIntensityAnalyzer()

for text in [
    "Il servizio è stato ottimo, tornerò sicuramente!",
    "Non mi è piaciuto per niente.",
    "Il treno parte alle otto.",
]:
    print(text, analyzer.polarity_scores(text))
```

Example output: [[FILL: run the snippet and paste the real output here, do not write it by hand]]

### Reading the output

As in the original VADER, `polarity_scores` returns four values: `neg`, `neu`, `pos` (the share of the text in each class) and `compound`, a normalized overall score between -1 (most negative) and +1 (most positive). [[CHECK: confirm these thresholds in your code]] A common convention is to treat `compound >= 0.05` as positive, `<= -0.05` as negative, and anything in between as neutral.

## The Italian lexicon

- File: `Vader_lexicon_ita.txt`
- Size: [[FILL: number of entries]]
- Format: [[FILL: describe the columns, e.g. tab-separated token and valence score]]
- How it was built: [[FILL: e.g. translation of the original lexicon + manual review of N entries / additions for Italian-specific words and expressions. Say who reviewed it and how disagreements were handled]]

## Limitations

- Lexicon-based: it does not understand context beyond the implemented rules, so sarcasm, irony and domain-specific vocabulary are often misjudged.
- Italian dialects, slang and spelling variants are covered only if present in the lexicon.
- [[FILL: any known failure cases you have seen]]

## Related work

- Original VADER: Hutto, C.J. and Gilbert, E.E. (2014). *VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text.* ICWSM-14.
- VADER-IT: Martinis, M.C., Zucco, C., Cannataro, M. (2022). *An Italian lexicon-based sentiment analysis approach for medical applications.* A separate Italian adaptation of VADER, aimed at healthcare reviews.
- FEEL-IT: Bianchi, F., Nozza, D., Hovy, D. (2021). *FEEL-IT: Emotion and Sentiment Classification for the Italian Language.* A BERT-based alternative, which needs a trained model rather than a lexicon.

## License

MIT. This project is derived from VADER by C.J. Hutto and Eric Gilbert, released under the MIT License; their copyright notice is kept in [`LICENSE`](LICENSE).

## Citation

If you use this tool in research, please cite the original VADER paper (above) and this repository:

```
Russo, A. VADER-Italian-Sentiment. GitHub repository,
https://github.com/AndreaRussoAgid/VADER-Italian-Sentiment
```
