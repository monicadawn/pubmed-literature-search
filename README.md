# PubMed and clinical trial search

This Python tool searches PubMed and ClinicalTrials.gov, retrieves matching research records, and writes results to JSON. Search terms are sent to those public services. Do not enter private patient information or other confidential content in search queries.

Requirements: Python 3, `requests`, `python-dotenv`, and network access. The tool uses public APIs. Search results can be incomplete and are not medical advice; review the original publications and study details.

```bash
python -m pip install requests python-dotenv
python pubmed_literature_search.py --query "rotator cuff rehabilitation" --max_pubmed 20 --max_trials 10 --output results.json
```

Run `python pubmed_literature_search.py --help` for all options. API limits and availability may change. The source code has been syntax checked, but live searches were not tested in this environment. Review generated results before sharing them.
