# MedData Curator

**Synthetic and educational medical datasets for AI researchers and developers.**

This repository supports the creation, documentation, packaging, and distribution of high-quality **100% synthetic** or publicly educational medical datasets. It is designed for MedTech builders, clinical NLP researchers, and AI developers who need privacy-safe data without real patient information.

> **Important:** This project exclusively uses synthetic data generated from public knowledge, clinical guidelines, and programmatic methods. It never uses real patient data.

## Project Goals

- Create well-documented, sellable synthetic medical datasets
- Provide clear dataset cards, data dictionaries, and generation methods
- Support online earning through digital products (Gumroad, Lemon Squeezy, Hugging Face samples, etc.)
- Maintain high standards for transparency, limitations, and licensing

## First Dataset Ideas

1. Synthetic SOAP Notes & ICD-10 Coding Benchmark
2. Synthetic Medical Triage & Symptom-Checker Multi-Turn Dialogues
3. Synthetic Lab Panel Interpretation & Reasoning Pack
4. Synthetic Medication Reconciliation & Clinical NER Corpus
5. USMLE-Style Clinical Vignettes with Distractor Rationales

## Repository Structure

```
meddata-curator/
├── README.md
├── LICENSE
├── .gitignore
├── docs/                  # Dataset cards, templates, guidelines
├── templates/             # Reusable generation and documentation templates
├── examples/              # Small sample datasets and notebooks
└── scripts/               # Generation and validation scripts (to be added)
```

## Workflow

1. Research demand (Hugging Face, Kaggle, GitHub discussions)
2. Design schema and generation method
3. Generate synthetic data + validate
4. Document thoroughly (dataset card, data dictionary, limitations, license)
5. Package (JSONL / CSV / Parquet + free sample + quickstart)
6. Distribute (free sample on Hugging Face/Kaggle + paid full version)

## Related Tools

- Open-source clinical NLP: MedSpaCy, scispaCy, OpenMed models, MedCAT
- Synthetic patient generation: Synthea
- Medical LLMs: MedGemma and others

## License

This repository is licensed under the MIT License. Individual datasets may carry their own licenses (recommended: clear research/commercial tiers).

## Author

Muhammad Umer — Founder, Astronaut Solutions  
Where Medicine Meets Artificial Intelligence
