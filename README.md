# Disease Gene & Pathway Discovery Pipeline

A network-biology pipeline that starts from a disease name, builds a protein interaction and pathway graph, ranks candidate genes and pathways using graph algorithms (including **Random Walk with Restart**), evaluates ranking performance, and generates a summary report with visualizations.

---

## 1. Pipeline Workflow (Step-by-Step)

Here is how `pipeline.py` works from start to finish:

1. **Choose a Disease (`Step 0`)**
   * Searches Open Targets for your disease query and lets you select the matching disease ID (EFO ID) for example "MONDO_0005180" for parkinson disease.
2. **Collect Known Disease Genes (`Step 1` — Open Targets)**
   * Downloads genes associated with the disease and their association scores.
   * High-scoring genes (`score >= 0.5`, or at least the top 30 genes) are selected as **seed genes** (our starting points).
3. **Build the Protein Interaction Network (`Step 2` — STRING)**
   * Finds high-confidence protein-protein interactions (`score >= 700`) around the seed genes to discover neighboring **candidate genes**.
4. **Map Genes to Biological Pathways (`Step 3` — Reactome)**
   * Retrieves human biological pathways (`Homo sapiens`) for every gene in the network.
5. **Count Literature Mentions (`Step 4` — PubMed)**
   * Counts how many PubMed papers mention each gene together with the disease name.
6. **Construct the Heterogeneous Graph (`Step 5` — NetworkX)**
   * Combines the disease, known/candidate genes, protein interactions, and pathways into a single network graph.
7. **Rank, Evaluate & Generate Outputs (`Step 6 & 7`)**
   * **Ranking:** Scores candidate genes and pathways using graph methods (`RWR`, degree-normalized `RWR`, `Shortest Path`, `Adamic-Adar`) alongside simple baselines (`degree`, `hypergeometric enrichment`, `pathway size`).
   * **Evaluation:** Hides 20% of the seed genes across 20 random splits to test which method best recovers the hidden disease genes and pathways (measured using **AUROC**, **Recall@20**, and **Precision@10**).
   * **Evidence & Reporting:** Fetches top PubMed abstracts for top candidate genes, optionally generates short LLM hypotheses, and saves the final report and network plots.

---

## 2. Requirements & Setup



### Installation

1. Install the required Python libraries:
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: `openai` is only needed if you enable LLM hypothesis generation.)*

3. Create a `.env` file and fill the key, email or anything that is required to PubMed requests and chosen LLM :
   ```env
    
    LLM_BASE_URL= 
    LLM_API_KEY= 
    LLM_MODEL=
   
    NCBI_EMAIL= 
    NCBI_API_KEY= 

   ```

---

## 3. How to Run `pipeline.py`

Run the script from your terminal by passing the disease name:

```bash
python pipeline.py
```
And Input the disease name Disease name directly e.g. "Parkinson" or using  disease ID (EFO ID) for example "MONDO_0005180"
### Common Command Options
*(Check `python pipeline.py --help` for the exact flags configured in your CLI block)*
* **Interactive mode (default):** Displays the top 5 matching diseases from Open Targets and asks you to pick a number.
* **Auto-select top match:** Automatically picks the first search result without waiting for keyboard input.
* **Refresh cached data:** Re-downloads data from APIs instead of reusing saved JSON files in `data/<disease_id>/`.

> **Tip for teammates:** Downloaded API responses are cached automatically inside `data/<disease_id>/`. If you re-run the same disease, Steps 1–4 will load almost instantly from cache!

---

## 4. Folder Structure & Output Files Explained

After running the pipeline, two folders are created:

```text
├── data/
│   └── <disease_id>/              # Cached raw & intermediate data
│       ├── opentargets.json
│       ├── string.json
│       ├── reactome.json
│       ├── reactome_cache.json
│       ├── pubmed_counts.json
│       └── pubmed_evidence.json
└── reports/
    └── <disease-name>_<disease_id>/  # Final results for our presentation/report
        ├── report.md
        ├── graph.png
        └── graph.html
```

### A. Final Output Files (`reports/<disease-name>_<disease_id>/`)

| File | What It Contains & How to Use It |
| :--- | :--- |
| **`report.md`** | **Main Summary Report.** Contains dataset statistics, cross-validation evaluation tables (AUROC, Recall@20, Precision@10), the top 10 candidate genes, the top 10 candidate pathways, PubMed literature counts, and evidence-based hypotheses. |
| **`graph.png`** | **Static Network Image.** A high-resolution figure ready to put into slides or reports. Shows how **top candidate genes** connect to **known seed genes**, **enriched pathways**, and the **disease**. |
| **`graph.html`** | **Interactive Network Visualization.** Open this file in any web browser to zoom, drag nodes, and hover over genes/edges to inspect scores and STRING interaction weights. |

