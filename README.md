# INFO 202 Final Project: Travel Scrapbook

**Natalie Crawford**

> **Recommended:** Open this project in the GitHub repository rather than from the ZIP file: [github.com/nataliecrawford/INFO202FinalProjectNatalieCrawford](https://github.com/nataliecrawford/INFO202FinalProjectNatalieCrawford/). The links between files, the rendered notebooks, and the report PDF all work there. The faceted browser also runs live at [nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford](https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/), so you don't need to download anything. The ZIP has the same files for offline use.

A faceted image collection of travel photos, with a hand-built facet taxonomy, a hand-labeled sample, classifier-predicted labels for the full collection, and a faceted browser for exploring it.

🔗 **Live site:** https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/
> It can also be open by downloading the facet browser html file and opening it locally.

---

## Contents

| Component | Location | Status |
|---|---|---|
| Data (images + captions) | `data/` | ✅ |
| Hand-classified sample | `hand-labeled/`, `facetlabeling/HandLabeled_NatalieCrawford.csv` | ✅ |
| Faceted browser | `facetbrowser_nataliecrawford.html` | ✅ |
| Classification code, inputs + output | `classification/` | ✅ |
| Retrieval system, query set, relevance judgments | `retrieval/` | ✅ |
| Written report | `final written report/` | ✅ |

---

## 1. Data

- **Images:** `data/images/`. The full collection, named by location (for example `amalfi_image1.JPG`, `barcelona_image1.JPG`).
- **Captions:** `data/imagecaptions.tsv`. One caption per image.
- **All labels:** `facetlabeling/AllLabels_NatalieCrawford.csv`.

## 2. Taxonomy and Hand-Classified Sample

- **Facet definitions:** [`facetlabeling/FacetDefinitions_NatalieCrawford.pdf`](facetlabeling/FacetDefinitions_NatalieCrawford.pdf)
- **Hand-labeled ground truth:** `Hand_Classified_Sample.csv` and `facetlabeling/HandLabeled_NatalieCrawford.csv`
  - **TODO:** say which file is the ground truth used by the classifier, or remove the duplicate.
- **Browsable view:** [Hand-Labeled Sample](https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/facetlabeling/LabelingFilesHtmls/hand_labeled.html)

## 3. Faceted Browser

- **Live version:** [Faceted Browser](https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/facetbrowser_nataliecrawford.html)
- **Source:** `facetbrowser_nataliecrawford.html`

**How to run it:** the browser is a single self-contained HTML file with no server, install or live service needed. Either:
1. Open the live link above, or
2. Download or clone this repo and open `facetbrowser_nataliecrawford.html` in any web browser.

The file is about 32 MB, so it may take a few seconds to load.

## 4. Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nataliecrawford/INFO202FinalProjectNatalieCrawford/blob/main/classification/final_project_classifier_nataliecrawford.ipynb)

- **Notebook:** `classification/final_project_classifier_nataliecrawford.ipynb`. It's too large for GitHub to preview, so use the Colab button above or the [PDF version](classification/final_project_classifier_nataliecrawford.ipynb%20-%20Colab.pdf).
- **Inputs** (in `classification/`):
  - `notebook_inputs` Contains the .zip file uploaded to run the notebook in colab
- **Predicted labels (output):**
  - `classification/predicted_labels_alldata_nataliecrawford.csv`
  - `facetlabeling/PredictedLabels_NatalieCrawford.csv`
- **Browsable views:**
  - [Classifier Predicted Labels](https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/facetlabeling/LabelingFilesHtmls/predicted_labels.html)
  - [Full Collection Labeled](https://nataliecrawford.github.io/INFO202FinalProjectNatalieCrawford/facetlabeling/LabelingFilesHtmls/full_info.html)

**How to run it:**
1. Click **Open in Colab** above.
2. In Colab, open the **Files** panel (folder icon on the left) and upload the input files listed above.
3. Choose **Runtime → Run all**.
4. The notebook writes the predicted labels to a CSV, which you can download from the Files panel.

## 5. Retrieval System

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nataliecrawford/INFO202FinalProjectNatalieCrawford/blob/main/retrieval/final_project_retrieval_nataliecrawford.ipynb)

Dense retrieval with CLIP (from HW5), evaluated on my own query set and relevance judgments and compared against the faceted browser. For each information need, the query goes to CLIP and the matching facet filter stands in for browsing.

- **Notebook (retrieval system code):** `retrieval/final_project_retrieval_nataliecrawford.ipynb`. Use the Colab button above or the [PDF version](retrieval/final_project_retrieval_nataliecrawford.ipynb%20-%20Colab.pdf).
- **Inputs** (in `retrieval/notebook_inputs/`):
  - `travel_photos_640px.zip` The photos and captions
  - `final_retrieval_data.zip` Contains `queries.csv`, `photo_facets_full.csv` (the full collection's facet labels) and `bm25_judgments.csv`
  - `judgements.csv` My relevance judgments
- **Query set:** `retrieval/notebook_inputs/queries.csv`. 12 information needs, each with a written need, the text query sent to CLIP, and the facet filter used for browsing.
- **Relevance judgments:** `retrieval/notebook_inputs/judgements.csv`. 118 binary judgments (1 = relevant, 0 = not), about 10 photos per need: CLIP's top 5 plus 5 random photos from that need's facet filter.
- **Results (output):**
  - `retrieval/retrieval_metrics_per_query.csv` P@5, AP@5 and nDCG@5 for CLIP, per query
  - `retrieval/browse_vs_query.csv` Facet filter precision vs. CLIP P@5 for each need, and which one did better

**How to run it:**
1. Click **Open in Colab** above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Choose **Runtime → Run all**.
4. When the notebook asks, upload `travel_photos_640px.zip`, then `final_retrieval_data.zip`, from `retrieval/notebook_inputs/`.
5. Section 6 writes `judgments_to_label.csv` with the photos to judge. To reuse my judgments, skip labeling and upload `judgements.csv` when section 7 asks for the judgments file.
6. The notebook writes the two results CSVs, which you can download from the Files panel.

## 6. Written Report
The full report is in [202 Final Project Report - Natalie Crawford.pdf](202%20Final%20Project%20Report%20-%20Natalie%20Crawford.pdf) (around 2,000 words, excluding AI statement and citations). It covers:

- **Taxonomy and theory (Section 2):** six facets, four of them invented, each with its classificatory principle, exclusivity rules, and orthogonality checks. It discusses classical vs. prototype categories (Glushko, Hearst, Lakoff) and the None/Other residual category.
- **Faceted browser (Section 3):** a standalone HTML browser for all 485 photos, with live filter counts, a model-prediction tag, a label-source filter, and CLIP/BM25 "Search by meaning."
- **Hand-classified sample (Section 4):** 300 photos, stratified across all 21 stops, used as ground truth.
- **Classification and error analysis (Section 5):** bag-of-words logistic regression per facet with 5-fold stratified cross-validation, compared with majority baselines. It also covers specific errors (london_image24, leeds_image19) and what the facets left out.
- **Retrieval and evaluation (Section 6):** BM25 vs. CLIP across 12 information needs with my own relevance judgments (P@5, MAP@5, nDCG@5), plus browsing vs. querying for each need.
- **What the scheme silences (Section 7):** a reflection drawing on Bowker & Star.
- **AI usage:** what Claude wrote, how I verified it, and what's still unclear.
