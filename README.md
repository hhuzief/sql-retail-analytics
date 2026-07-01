
Ghana 2024 Election Media Analysis
Live demo: https://2024elections-gzvwqour9wuhxiyrx4kecq.streamlit.app/

One-sentence summary A Streamlit dashboard and analysis pipeline that ingests, standardizes, and explores Ghanaian news content (multiple outlets) to surface dominant topics, temporal trends, and visual summaries (word clouds, plots) related to the 2024 Ghana elections.

What this project does
Collects and standardizes articles from several Ghanaian news sources.
Performs exploratory analyses and visualizations (time series, distributional plots).
Uses topic modeling (LDA) and text-vectorization to identify dominant themes per source and over time.
Provides an interactive Streamlit dashboard for exploration and sharing of results.
Stack
Language(s): Python (primary)
Framework / runtime: Streamlit app for the interactive UI
Notable libraries: pandas, numpy, matplotlib, seaborn, scikit-learn (LDA + CountVectorizer), wordcloud, Streamlit
Repository layout
Top-level entries (key files / data present in the repository)

Elections_project (1).py — Main Streamlit application and analysis pipeline (interactive dashboard; contains plotting, text processing, LDA topic-model pipeline, word clouds, CSS styling).
Elections_project.py — (empty placeholder file)
requirement.txt — Project dependencies (see notes below).
citinewsroom_standardised.csv — Standardized article dataset (Citi Newsroom).
daily_guide_standardised.csv — Standardized article dataset (Daily Guide).
gbc_standardised.csv — Standardized article dataset (GBC).
ghana_news_agency_standardised.csv — Standardized article dataset (GNA).
ghanaian_times_standardised.csv — Standardized article dataset (Ghanaian Times).
the_chronicle_standardised.csv — Standardized article dataset (The Chronicle).
README.md — (this file to add)
How it fits together:

The app (Elections_project (1).py) reads the standardized CSVs, concatenates and normalizes them, applies a CountVectorizer to the combined text, fits an LDA model (LatentDirichletAllocation), and exposes interactive visualizations: topic summaries, per-source topic counts, word clouds, and time-based visual metrics. Matplotlib and seaborn are used for plotting; WordCloud for visual token summaries. The Streamlit UI wraps these elements into a navigation layout for exploration.
Main features / screens (as implemented in the Streamlit app)
Overview / headline metrics (per-source article counts, sample statistics)
Topic modeling panel: LDA topics, top-n words per topic, label mapping (custom label sets included)
WordCloud views per topic / per source
Time series / trend charts showing topic prevalence over time
Export / save visualization utilities (helper functions to convert figures to PNG buffer for display)
CSS styling embedded in the app for a clean UI
Quickstart — run locally
Clone the repository: git clone https://github.com/hhuzief/Gh-election-analysis.git cd Gh-election-analysis

Install dependencies

The repository includes requirement.txt (note: it may contain typos; below is a recommended corrected list). To install all required packages: pip install -r requirement.txt
If you prefer a corrected file, create requirements.txt with the following recommended packages and then run pip: streamlit pandas numpy matplotlib seaborn scikit-learn wordcloud
Run the Streamlit app

If the main app file name contains spaces, use quotes: streamlit run "Elections_project (1).py"
If you rename the file to something without spaces (recommended), run: streamlit run elections_app.py
Notes:

The repository’s Elections_project (1).py is the interactive app containing CSS, plotting helpers, vectorizer/LDA pipeline code and dataset loaders. The empty Elections_project.py appears to be a placeholder and is not used.
If you plan to deploy or run on a server, ensure your Python environment includes the packages above and that the CSV data files are present in the working directory.
Data
Included standardized CSV datasets (pre-processed to a common schema)

citinewsroom_standardised.csv
daily_guide_standardised.csv
gbc_standardised.csv
ghana_news_agency_standardised.csv
ghanaian_times_standardised.csv
the_chronicle_standardised.csv
Each CSV contains the article text and metadata needed by the app (date, source, and content). The app reads these files using pandas.read_csv and concatenates them for downstream processing.

Modeling & methods (summary)
Text vectorization: scikit-learn CountVectorizer (used to produce document-term matrices).
Topic modeling: LatentDirichletAllocation from scikit-learn to extract interpretable topics. The app exposes topic-to-label mapping and shows top-n words per topic.
Visualization: Matplotlib + seaborn for charts plus WordCloud to visualize dominant tokens for topics or sources.
Evaluation/metrics: The app includes utilities to compute and display basic distributional metrics and to save figures for display in Streamlit.
Known issues and recommendations
Dependency list in requirement.txt appears to have a few typos:
"scikit-learning_curve()" should be replaced by scikit-learn
"WordCloud" package name is wordcloud
Consider renaming requirement.txt -> requirements.txt for convention and tooling compatibility
The app filename includes parentheses/spaces: consider renaming the script to a simpler name (e.g., app.py or elections_app.py) so Streamlit and automation tools handle it more predictably.
Ensure the CSVs are UTF-8 encoded and that large CSVs are acceptable for your environment (some files are several MB).
Suggestions for next steps / Improvements
Add a small sample dataset (or a CLI option) so users can run the app even without all CSVs in place.
Add a requirements.txt with pinned versions to make reproducible environments simpler.
Add unit tests for core preprocessing functions (vectorization, LDA topic extraction, dataset loaders).
Add a short walkthrough or embedded help text in the Streamlit UI describing how to interpret the LDA topics and metrics.
Contributing
Open an issue or submit a PR with a clear description of the change.
If you add or modify dependencies, update requirements.txt and include rationale.
For data updates, ensure CSV standardization steps are reproducible (include preprocessing code or notes).

Acknowledgements
Built with Streamlit, pandas, scikit-learn, matplotlib, seaborn, and WordCloud
