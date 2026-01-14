# Open Library Books with Descriptions

A curated subset of the Open Library data dump containing approximately **1.78 million book works with human-written descriptions**.

This dataset is designed for **NLP, semantic search, embeddings, and recommendation system experiments**. It is significantly more practical than the raw Open Library dump and can be used directly in Kaggle notebooks or ML pipelines.

---

## Dataset Contents

Each record represents a single Open Library work (book) and includes the following fields:

- **work_id**  
  Stable Open Library work identifier (e.g. `/works/OL12345W`)

- **title**  
  Book title

- **description**  
  Human-written description or synopsis

**Format:** JSON Lines (`.jsonl`)  
**Total records:** ~1,782,000  

---

## Kaggle Dataset

The dataset is also available on Kaggle for easy access and use in notebooks:

**Kaggle link:**  
https://www.kaggle.com/datasets/abdallamohamed312/open-library-works-with-descriptions-jsonl/

Using the Kaggle version is recommended if you want to:
- Run experiments directly in Kaggle notebooks
- Avoid downloading large files locally
- Reproduce results easily

---

## Data Source

This dataset is derived from the official Open Library data dump:

- Website: https://openlibrary.org  
- Data dumps: https://openlibrary.org/data  

### Processing Steps

1. Streamed the full Open Library dump (~116 million records)
2. Filtered records to `/type/work` only
3. Extracted and normalized the `description` field
4. Discarded works without usable descriptions
5. Wrote the result incrementally to JSONL format

---

## Intended Use

This dataset is suitable for:

- Natural Language Processing (NLP)
- Text embeddings and semantic search
- Book recommendation systems
- Topic modeling
- Text classification
- Dataset benchmarking

It is **not intended** to be a complete mirror of Open Library.  
For full metadata (authors, editions, ISBNs), use the original dump.

---

## Usage Example

```python
import json

with open("openlibrary_works_with_descriptions.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        record = json.loads(line)
        print(record["title"])
        print(record["description"][:200])
        print("-" * 40)
```

## License and Attribution

This dataset is derived from **Open Library**, which is released under the
**Open Data Commons Attribution License (ODC-BY 1.0)**.

If you use this dataset, please attribute:

Data derived from Open Library (openlibrary.org)

License details:
https://opendatacommons.org/licenses/by/1-0/

## Limitations

- Description quality and length vary

- Language is not strictly filtered (mostly English)

- Some works may represent non-book media

- Metadata completeness is not guaranteed
