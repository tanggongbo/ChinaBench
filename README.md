# ChinaBench

The first large-scale, systematic benchmark specifically engineered to evaluate the cognitive understanding of contemporary China.

## Overview

ChinaBench introduces a **three-dimensional evaluation framework** that spans three administrative and societal layers — **Nation**, **Local**, and **Society** — while simultaneously gauging both **memory** and **understanding** at the cognitive level.

Leveraging an LLM-assisted generation pipeline coupled with a rigorous multi-round, human-in-the-loop verification mechanism, ChinaBench constructs **12,615 high-quality test items** across diverse topical domains. Furthermore, ChinaBench features a novel **terminology back-translation task** designed to evaluate an LLM's bidirectional terminology alignment and cross-lingual conceptual stability.

## Framework

![ChinaBench Framework](framework.png)

## Data Sources

The curated source corpora are stratified across three levels:

1. **Nation level**: Foundational top-level directive texts defining national governance, including *Volumes I–IV of The Governance of China*, the 14th and 15th Five-Year Plans, and official definitions from the "Keywords of China" database.
2. **Local level**: Official 14th and 15th Five-Year development plan proposals and outlines aggregated across all provinces, autonomous regions, and municipalities in mainland China.
3. **Society level**: Organic socio-cultural buzzwords and extensive semantic interpretations published by the authoritative linguistic journal *Yaowen Jiaozi* (咬文嚼字).

## Dataset

The dataset consists of the following files:

| File | Description |
|------|-------------|
| `nation.json` | Nation-level test items |
| `local.json` | Local/subnation-level test items |
| `society.json` | Society-level test items |
| `term-translation.json` | Terminology back-translation task items |

### Data Format

- **Nation / Local / Society**: Each item contains `data` (question, choices, answer, explanation) and `metadata` (source, label, type).
- **Term Translation**: Each item contains only the `question` (a Chinese term to be translated back and forth).
