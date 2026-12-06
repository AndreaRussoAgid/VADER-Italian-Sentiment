# VADER Italian Sentiment

**A lightweight, lexicon- and rule-based sentiment analysis tool for Italian text.**

![Python](https://img.shields.io/badge/Python-3-blue)
![Language](https://img.shields.io/badge/Language-Italian-green)
![NLP](https://img.shields.io/badge/NLP-Rule--based-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

## Overview

VADER Italian Sentiment is a Python adaptation of [VADER (Valence Aware Dictionary and sEntiment Reasoner)](https://github.com/cjhutto/vaderSentiment), developed by C. J. Hutto and E. E. Gilbert (2014).

The Italian adaptation, developed by **Andrea Russo, Ph.D.**, introduces a dedicated Italian sentiment lexicon and modifies linguistic rules to analyse sentiment directly in Italian, without translating the input into English.

The tool estimates both sentiment polarity (positive, negative or neutral) and intensity. It is designed for short, informal texts and can be integrated into natural language processing (NLP) workflows, social media monitoring systems, research projects and business intelligence pipelines.

## Key Features

- Dedicated Italian sentiment lexicon containing over 7,500 records (including repeated entries).
- Italian negation rules and sentiment modifiers, such as `non`, `mai`, `molto` and `estremamente`.
- Sentiment adjustments based on capitalisation, punctuation and local word context.
- Support for recognised emoticons and emoji-to-text conversion through an external emoji lexicon.
- Four numerical sentiment scores: positive, negative, neutral and compound.
- Local, deterministic inference using Python's standard library.
- No model training, GPU or external API required for core sentiment analysis.
- Customisable lexicon and linguistic rules for domain-specific applications.
- Integration with automated data processing and analytics pipelines.

## Repository Structure

```text
VADER-Italian-Sentiment/
├── README.md
├── Vader_lexicon_ita.txt      # Italian sentiment lexicon
└── vaderSentiment_ita.py      # Sentiment analysis engine
```

The engine also requires `emoji_utf8_lexicon.txt`, which must be added alongside the Python module before use.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/AndreaRussoAgid/VADER-Italian-Sentiment.git
cd VADER-Italian-Sentiment
```

### 2. Add the emoji lexicon

Download the [emoji lexicon from the original VADER repository](https://github.com/cjhutto/vaderSentiment/blob/master/vaderSentiment/emoji_utf8_lexicon.txt) and save it as `emoji_utf8_lexicon.txt` in the same directory as `vaderSentiment_ita.py`.

Alternatively, run:

```bash
python -c "from urllib.request import urlretrieve; urlretrieve('https://raw.githubusercontent.com/cjhutto/vaderSentiment/master/vaderSentiment/emoji_utf8_lexicon.txt', 'emoji_utf8_lexicon.txt')"
```

### 3. Initialise the analyser

Python 3 is required. No third-party Python packages are needed for the core analyser.

The repository's lexicon filename starts with an uppercase `V`, whereas the module's default argument starts with a lowercase `v`. Pass the actual filename explicitly to avoid errors on case-sensitive systems such as Linux.

```python
from vaderSentiment_ita import SentimentIntensityAnalyzer

analyzer = SentimentIntensityAnalyzer(
    lexicon_file="Vader_lexicon_ita.txt",
    emoji_lexicon="emoji_utf8_lexicon.txt"
)
```

## Quick Start

```python
text = "Questo prodotto è molto utile!"

scores = analyzer.polarity_scores(text)

print(scores)
```

Example output:

```python
{
    'neg': 0.0,
    'neu': 0.349,
    'pos': 0.651,
    'compound': 0.6793
}
```

### Analyse Multiple Texts

```python
texts = [
    "Questo prodotto è utile.",
    "Questo prodotto è molto utile!",
    "Non è utile.",
    "Oggi il servizio è stato pessimo."
]

for text in texts:
    scores = analyzer.polarity_scores(text)
    print(f"{scores['compound']:+.4f} | {text}")
```

| Italian text | Compound score |
| --- | ---: |
| Questo prodotto è utile. | +0.6124 |
| Questo prodotto è molto utile! | +0.6793 |
| Non è utile. | -0.4973 |
| Oggi il servizio è stato pessimo. | -0.2500 |

These examples were obtained by running the supplied Python implementation and Italian lexicon on plain text, with a minimal test emoji mapping. They illustrate functionality, not benchmark accuracy.

## Understanding Sentiment Scores

The analyser returns four numerical indicators:

| Score | Range | Description |
| --- | --- | --- |
| `pos` | 0 to 1 | Relative positive sentiment contribution |
| `neu` | 0 to 1 | Relative neutral contribution |
| `neg` | 0 to 1 | Relative negative sentiment contribution |
| `compound` | -1 to +1 | Normalised overall sentiment intensity and polarity |

The three component scores generally sum to approximately 1 for non-empty inputs, subject to rounding.

Empty input returns zero for all four scores.

These values are not calibrated class probabilities or model confidence scores.

### Sentiment Classification

For applications requiring discrete sentiment labels, the conventional VADER thresholds can be used as a starting point:

| Classification | Compound score |
| --- | --- |
| Positive | >= 0.05 |
| Neutral | Between -0.05 and 0.05, exclusive |
| Negative | <= -0.05 |

```python
def classify_sentiment(compound):

    if compound >= 0.05:
        return "positive"

    if compound <= -0.05:
        return "negative"

    return "neutral"


scores = analyzer.polarity_scores(
    "Questo servizio è fantastico!"
)

print(classify_sentiment(scores["compound"]))
```

These thresholds are inherited conventions, not thresholds independently calibrated for this Italian adaptation. Adjust and validate them against labelled data from your target domain.

## Methodology

The analysis engine combines a sentiment dictionary with contextual linguistic heuristics.

The processing workflow consists of the following steps:

1. Load lexical sentiment values and emoji descriptions from UTF-8 text files.
2. Convert recognised emoji characters into textual descriptions.
3. Tokenise the input text.
4. Assign sentiment valence to recognised tokens.
5. Adjust sentiment valence using negation, degree modifiers, capitalisation and selected contextual rules.
6. Account for punctuation emphasis.
7. Aggregate token-level sentiment.
8. Return positive, neutral, negative and normalised compound scores.

### Processing Architecture

```mermaid
flowchart TD
    A[Italian Text Input] --> B[Text Preprocessing]
    B --> C[Emoji Conversion]
    C --> D[Tokenisation]
    D --> E[Lexicon Matching]

    L[Italian Sentiment Lexicon] --> E

    E --> F[Contextual Linguistic Rules]

    R1[Negation] --> F
    R2[Intensifiers and Dampeners] --> F
    R3[Capitalisation] --> F

    F --> G[Punctuation Emphasis]
    G --> H[Sentiment Aggregation]

    H --> I[Positive Score]
    H --> J[Neutral Score]
    H --> K[Negative Score]
    H --> M[Compound Score]
```

### Compound Score Normalisation

The compound score is computed from the adjusted sentiment sum using the original VADER normalisation:

```text
compound = s / sqrt(s² + 15)
```

Where:

- `s` represents the aggregated sentiment valence.
- `15` is the normalisation parameter inherited from VADER.
- The resulting compound score ranges from -1 to +1.

The Italian adaptation maintains the original VADER architecture while introducing Italian lexical resources and linguistic modifiers.

Unlike neural sentiment classifiers, it does not require a trained model at inference time.

## Italian Sentiment Lexicon

The Italian sentiment lexicon is stored in:

```text
Vader_lexicon_ita.txt
```

It is a tab-separated UTF-8 text file containing lexical entries, sentiment valence values and additional rating-related fields.

### Lexicon Overview

| Metric | Value |
| --- | ---: |
| Total records | 7,528 |
| Unique lexical keys | 5,422 |
| Unique multiword expressions | 499 |
| Additional duplicate occurrences | 2,106 |

The analyser currently reads only the first two columns: the lexical entry and its sentiment valence.

Example:

```text
utile        1.4
schifo      -1.8
buonissimo   2.4
```

The examples above show the token and its stored valence. In the actual file, the columns are separated by tabs.

The dictionary can be extended with:

- New Italian vocabulary.
- Domain-specific terminology.
- Informal expressions.
- Social media slang.
- Abbreviations.
- Custom sentiment scores.

Repeated keys are resolved by keeping the last value encountered in the file. The remaining columns are not used by the current scoring engine.

Multiword expressions stored in the dictionary are not necessarily recognised as complete expressions by the current tokenisation and matching logic.

## Linguistic Rules

The Italian adaptation includes several mechanisms for adjusting sentiment intensity.

### Negation

Negative expressions can modify the polarity of sentiment-bearing words.

Examples of Italian negation terms include:

```text
non
mai
nessuno
niente
senza
```

### Intensifiers and Dampeners

Sentiment modifiers can increase or decrease sentiment intensity.

Examples of intensifiers:

```text
molto
estremamente
assolutamente
incredibilmente
completamente
```

Examples of dampeners:

```text
quasi
leggermente
parzialmente
scarsamente
meno
```

### Capitalisation

Capitalisation can be interpreted as emphasis when uppercase words appear alongside lowercase words.

### Punctuation

Repeated exclamation marks and question marks can influence the final sentiment intensity.

### Emoticons and Emojis

The analyser supports recognised textual emoticons and converts recognised emoji characters into textual descriptions using an external emoji lexicon.

The sentiment contribution of emojis depends on whether their descriptions match entries recognised by the Italian sentiment lexicon.

## Integration with Data Analytics Pipelines

VADER Italian Sentiment can be integrated into automated data processing workflows to enrich textual datasets with sentiment metadata.

### Example: CSV Dataset Processing

For larger datasets, the analyser can be combined with pandas.

Install the optional dependency:

```bash
python -m pip install pandas
```

The input CSV file must contain a column named `text`.

```python
import pandas as pd

from vaderSentiment_ita import SentimentIntensityAnalyzer


analyzer = SentimentIntensityAnalyzer(
    lexicon_file="Vader_lexicon_ita.txt",
    emoji_lexicon="emoji_utf8_lexicon.txt"
)


def classify_sentiment(compound):

    if compound >= 0.05:
        return "positive"

    if compound <= -0.05:
        return "negative"

    return "neutral"


# Load the dataset
df = pd.read_csv("input.csv")


# Handle missing values and apply sentiment analysis
scores = (
    df["text"]
    .fillna("")
    .astype(str)
    .map(analyzer.polarity_scores)
)


# Convert sentiment scores into structured columns
sentiment_df = pd.DataFrame(
    scores.tolist(),
    index=df.index
)


# Merge sentiment metadata with the original dataset
result = df.join(
    sentiment_df.add_prefix("sentiment_")
)


# Assign sentiment labels
result["sentiment_label"] = (
    result["sentiment_compound"]
    .map(classify_sentiment)
)


# Export the enriched dataset
result.to_csv(
    "sentiment_results.csv",
    index=False,
    encoding="utf-8"
)
```

The resulting dataset contains the original data and five additional variables:

| Variable | Description |
| --- | --- |
| `sentiment_pos` | Positive sentiment contribution |
| `sentiment_neu` | Neutral sentiment contribution |
| `sentiment_neg` | Negative sentiment contribution |
| `sentiment_compound` | Normalised sentiment score |
| `sentiment_label` | Positive, neutral or negative classification |

### Data Pipeline Architecture

```mermaid
flowchart LR
    A[Data Sources] --> B[Data Ingestion]
    B --> C[Text Preprocessing]
    C --> D[VADER Italian Sentiment]
    D --> E[Sentiment Metadata]
    E --> F[Structured Dataset]
    F --> G[Data Analytics]
    F --> H[Dashboards]
    F --> I[Automated Reporting]
```

## Potential Applications

VADER Italian Sentiment can be used as a component of larger NLP and data analytics systems.

Potential applications include:

- Social media monitoring.
- Social intelligence and digital communication research.
- Customer feedback analysis.
- Product and service review analysis.
- Business intelligence.
- Market and competitor intelligence.
- News and media monitoring.
- Longitudinal sentiment analysis.
- Computational social science.
- Automated text enrichment.
- Exploratory data analysis.
- Baseline models for comparison with transformer-based sentiment classifiers.

## Technical Characteristics

| Characteristic | Description |
| --- | --- |
| Programming language | Python |
| NLP approach | Lexicon-based and rule-based |
| Target language | Italian |
| Model training required | No |
| GPU required | No |
| External API required for inference | No |
| Core dependencies | Python standard library |
| Optional dependencies | pandas |
| Lexicon format | Tab-separated UTF-8 text file |
| Input | Text strings |
| Output | Structured Python dictionary |
| Execution | Local |
| Customisable lexicon | Yes |
| Customisable linguistic rules | Yes |

## Limitations

This repository is a research-oriented adaptation rather than a fully validated production sentiment classifier.

The current implementation has several limitations:

- Some inherited contextual rules are still English-specific, including the contrastive conjunction `but`. Italian equivalents such as `ma` need further localisation.
- Token-level matching does not provide complete coverage of Italian morphology, multiword expressions or complex negation scope.
- Emoji scoring depends on the external descriptions and their coverage in the Italian lexicon.
- The upstream emoji dictionary contains English descriptions and is not a fully localised Italian emoji resource.
- The lexicon contains duplicate entries and rating metadata that would benefit from a dedicated data-quality review.
- Duplicate entries are not averaged automatically.
- Sarcasm, irony, implicit meaning and domain-specific language may produce misleading results.
- No independent benchmark results are currently provided in this repository.

Accuracy, precision, recall and F1-score should be evaluated on labelled Italian data before relying on the tool in production environments.

## Future Development

Potential improvements include:

- Expansion and validation of the Italian sentiment lexicon.
- Lexicon deduplication and data quality checks.
- Improved handling of Italian linguistic structures.
- Extended multiword expression recognition.
- Complete localisation of contextual rules.
- Development of an Italian emoji lexicon.
- Improved handling of slang and social media expressions.
- Automated unit and regression testing.
- Benchmarking against labelled Italian sentiment datasets.
- Comparison with transformer-based NLP models.
- Python package distribution through PyPI.
- REST API implementation.
- Docker containerisation.

## Citation

If you use this adaptation in academic research, publications or software projects, please acknowledge this repository and cite mine and the original VADER publication:

> Hutto, C. J., & Gilbert, E. E. (2014). VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text. Proceedings of the Eighth International AAAI Conference on Weblogs and Social Media (ICWSM).

### BibTeX

```bibtex
@inproceedings{hutto2014vader,
  title={VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text},
  author={Hutto, C. J. and Gilbert, Eric E.},
  booktitle={Proceedings of the International AAAI Conference on Web and Social Media},
  year={2014},
  volume={8},
  number={1},
  pages={216--225}
}
```

## Acknowledgements

This project is based on the original VADER Sentiment Analysis implementation developed by C. J. Hutto.

Original repository:

- [VADER Sentiment Analysis](https://github.com/cjhutto/vaderSentiment)

The Italian adaptation was developed by Andrea Russo, Ph.D., and introduces Italian lexical resources and linguistic rules.

## Licence

The original VADER implementation is distributed under the MIT License.

This Italian adaptation is also declared MIT-licensed in the repository documentation.

See the [original VADER repository](https://github.com/cjhutto/vaderSentiment) for the upstream licence and copyright notices.

## Author

**Andrea Russo, Ph.D.**

PhD in Physics of Complex Systems  
Data Science | Natural Language Processing | Computational Social Science

- GitHub: [AndreaRussoAgid](https://github.com/AndreaRussoAgid)
- Website: [andrearussophd.github.io](https://andrearussophd.github.io)
- LinkedIn: [Andrea Russo, Ph.D.](https://www.linkedin.com/in/andrea-russo-phd)

## Contributions

Contributions, suggestions and bug reports are welcome.

Potential contributions include improvements to the Italian lexicon, linguistic rules, documentation, testing and performance evaluation.

Please use GitHub Issues or submit a Pull Request.

---

**VADER Italian Sentiment — Lexicon-based Natural Language Processing for Italian text.**
