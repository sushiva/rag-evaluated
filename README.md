# RAG Evaluated - Comprehensive Evaluation Framework

> RAG system with complete evaluation framework demonstrating 77.9% retrieval accuracy across 249 test questions.

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/streamlit-1.28+-red.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Accuracy](https://img.shields.io/badge/accuracy-77.9%25-success.svg)](https://github.com/sushiva/rag-evaluated)

## Overview

This repository extends [rag-basic](https://github.com/sushiva/rag-basic) with a comprehensive evaluation framework to validate RAG system performance. It demonstrates how to properly evaluate retrieval quality and generation accuracy using both automated and manual testing approaches.

**Key Features:**
- 249 auto-generated test questions across 3 complexity levels
- 15 expert-curated questions with 4-metric evaluation
- Detailed performance analytics and visualizations
- Multi-LLM comparison framework

## Evaluation Results

### Retrieval Performance

| Metric | Score | Description |
|--------|-------|-------------|
| **Retrieval Accuracy** | 77.9% | Correct chunk in top-3 results |
| **Mean Reciprocal Rank** | 0.82 | Average position of correct chunk |
| **Questions Tested** | 249 | Auto-generated questions |

### Generation Quality (15 Expert Questions)

| Metric | Score | Scale |
|--------|-------|-------|
| **Semantic Similarity** | 0.787 | 0-1 |
| **Relevance** | 4.2/5 | 1-5 |
| **Coherence** | 4.5/5 | 1-5 |
| **Groundedness** | 4.3/5 | 1-5 |
| **Overall Quality** | 0.647 | 0-1 |

## Quick Start

```bash
# Clone repository
git clone https://github.com/sushiva/rag-evaluated.git
cd rag-evaluated

# Install dependencies
pip install -r requirements.txt

# Run application with evaluation tabs
streamlit run app.py
```

Navigate through tabs:
- **Ask Questions** - Interactive chatbot
- **Overview** - Summary metrics
- **Retrieval Evaluation** - Detailed retrieval analysis
- **Generation Quality** - LLM comparison
- **Combined Analysis** - Cross-metric insights
- **Full Report** - Comprehensive case study

## Evaluation Framework

### Two-Track Approach

**Track 1: Auto-Generated Questions (Scale)**
- 249 questions across basic/intermediate/advanced levels
- Generated using GPT-4
- Tests retrieval accuracy at scale
- Covers diverse query patterns

**Track 2: Golden Dataset (Quality)**
- 15 expert-curated questions
- Manual reference answers
- 4-metric evaluation framework
- Validates generation quality

### Evaluation Metrics

**Retrieval Metrics**
- **Accuracy@K**: Is correct chunk in top-K results?
- **Mean Reciprocal Rank**: Average position of correct answer
- **Coverage**: Percentage of questions answerable

**Generation Metrics**
- **Semantic Similarity**: Cosine similarity to reference answer
- **Relevance**: Does answer address the question? (1-5)
- **Coherence**: Logical flow and structure (1-5)
- **Groundedness**: Answer based on retrieved context (1-5)

## Project Structure

```
rag-evaluated/
├── app.py                          # Streamlit app with evaluation tabs
├── evaluator_4metrics.py          # Evaluation framework
├── src/
│   ├── rag_system.py              # Core RAG logic
│   ├── rag_system_multimodel.py   # Multi-LLM support
│   └── question_generator.py      # Question generation
├── data/
│   ├── chunks.json                # Document chunks
│   └── embeddings.pkl             # Embeddings
├── results/
│   ├── auto_evaluation.json       # 249 questions results
│   └── golden_dataset_4metric_evaluation.json
├── golden_data/
│   └── golden_dataset_apple_organization.json
├── COMPREHENSIVE_CASE_STUDY_REPORT.txt
└── requirements.txt
```

## Key Findings

### What Worked Well

**Retrieval**
- 77.9% accuracy shows strong semantic matching
- Best performance on factual questions
- Chunking strategy (500 tokens, 50 overlap) effective

**Generation**
- Claude 3.5 Sonnet performed best overall
- High coherence across all models (4.5/5)
- Strong groundedness in retrieved context

### Areas for Improvement

- Advanced reasoning questions (65% accuracy)
- Multi-hop queries requiring multiple chunks
- Questions requiring synthesis across sections

### LLM Comparison

| Model | Relevance | Coherence | Groundedness | Overall |
|-------|-----------|-----------|--------------|---------|
| Claude 3.5 Sonnet | 4.4/5 | 4.7/5 | 4.5/5 | 0.68 |
| GPT-4o | 4.2/5 | 4.6/5 | 4.3/5 | 0.65 |
| Gemini 2.0 Flash | 4.0/5 | 4.3/5 | 4.1/5 | 0.62 |

## Running Evaluations

### Evaluate Retrieval

```bash
python evaluator_4metrics.py --mode retrieval --output results/
```

### Evaluate Generation

```bash
python evaluator_4metrics.py --mode generation --llm claude --output results/
```

### Generate Questions

```bash
python src/question_generator.py --count 50 --complexity mixed
```

## Evaluation Best Practices

Based on this project's learnings:

**Question Generation**
- Mix complexity levels (30% basic, 50% intermediate, 20% advanced)
- Include diverse query patterns
- Validate questions manually

**Reference Answers**
- Use domain experts for golden dataset
- Keep reference answers concise
- Focus on key information

**Metrics Selection**
- Use multiple complementary metrics
- Balance automated and manual evaluation
- Consider both retrieval and generation

**Sample Size**
- 200+ questions for statistical significance
- 10-20 golden questions for quality validation
- Test edge cases explicitly

## Comparison with Basic Version

| Aspect | rag-basic | rag-evaluated |
|--------|-----------|---------------|
| **Purpose** | Learning & experimentation | Validation & metrics |
| **Evaluation** | Mentioned in README | Full framework included |
| **Complexity** | Minimal (~10 files) | Comprehensive (~17 files) |
| **Best For** | Understanding concepts | Proving performance |

Use [rag-basic](https://github.com/sushiva/rag-basic) for:
- Learning RAG fundamentals
- Quick experimentation
- Building custom implementations

Use **rag-evaluated** for:
- Demonstrating performance
- Validating improvements
- Understanding evaluation methodology

## Future Enhancements

Potential improvements to evaluation:

- Add cross-encoder re-ranking evaluation
- Test with different embedding models
- Evaluate hybrid search approaches
- Add adversarial question dataset
- Implement A/B testing framework
- Add cost analysis per query

## Related Projects

- [rag-basic](https://github.com/sushiva/rag-basic) - Clean, minimal implementation
- [rag-casestudy-v3](https://github.com/sushiva/rag-casestudy-v3) - Production deployment

## Resources

**Papers**
- [RAG: Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)
- [Evaluation of RAG Systems](https://arxiv.org/abs/2309.15217)

**Tools**
- [RAGAS](https://github.com/explodinggradients/ragas) - RAG evaluation framework
- [LangChain Evaluators](https://python.langchain.com/docs/guides/evaluation/)

**Case Study Source**
- HBR: "How Apple Is Organized For Innovation"

## License

MIT License - free for learning and commercial use.

## Author

**Sudhir Shivaram** - Machine Learning Engineer

- Portfolio: [sushiva.github.io](https://sushiva.github.io)
- Blog: [Technical Deep-Dives](https://sushiva.github.io/sudhir-tech-blog)
- GitHub: [@sushiva](https://github.com/sushiva)

## Citation

If you use this evaluation framework in your work:

```bibtex
@misc{shivaram2024ragevaluated,
  author = {Shivaram, Sudhir},
  title = {RAG Evaluated: Comprehensive Evaluation Framework},
  year = {2024},
  publisher = {GitHub},
  url = {https://github.com/sushiva/rag-evaluated}
}
```

---

Found this evaluation framework helpful? Star the repo and check out [rag-basic](https://github.com/sushiva/rag-basic) for the foundational implementation!