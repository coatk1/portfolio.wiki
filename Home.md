# portfolio
A portfolio of professional projects

## Python Library for Multi-Source API Querying (August 2023 – Present)

* **Description**: Build and deploy a Python library standardizing API and web page queries across the Intelligence Community (IC), ensuring consistency in counter-terrorism data collation.
* **Technologies Used**: pandas, beautifulsoup4, lxml, PyPDF2, pytest
* **Impact**: Deployed via Jenkins to Anaconda Enterprise; with 50+ downloads and adopted across multiple IC teams.

## Python Certificate Request Library (August 2023 – Present)

* **Description**: Develop a Python package enabling seamless API requests with user certificates, improving secure data access for IC data scientists.
* **Technologies Used**: pandas, pyOpenSSL, requests, urllib3, pytest
* **Impact**: Deployed via Jenkins to Anaconda Enterprise; with 100+ downloads and adopted across multiple IC teams.

## Encrypted Mobile Applications Model (April 2024 – December 2024)

* **Description**: Built and deployed a Named Entity Recognition system with a custom BERT-cased model to extract entities from internal reports, identify groups of interest, and compute co-occurrence statistics with encrypted mobile applications.
* **Technologies Used**: pandas, regex, spaCy, scikit-learn, transformers, PyTorch, seaborn
* **Impact**: Developed a dual-head BERT model (token and pooled classification) to accurately detect encrypted app mentions and reduce false positives from ambiguous terms (i.e., Signal, Session, Conversation, etc.). Generated Excel outputs with co-occurrence counts and pivot tables (within 25-token proximity), integrated into the 2023 and 2024 production reporting pipeline.

## Finance Ledger (February 2023 – December 2024)

* **Description**: Developed a Named Entity Recognition (NER) pipeline to extract financial transactions from web-based text reports, automating the creation of Excel outputs for Tableau visualization. This solution extended the **Automated Report Entity Extraction** project by integrating S-BERT embeddings with a Support Vector Classifier (SVC) model to classify transaction types and enhance efficiency.
* **Technologies Used**: pandas, regex, spaCy, scikit-learn, transformers, PyTorch
* **Impact**: The system saved ~80 hours/month of manual data entry by automating extraction and classification, allowing intelligence analysts to focus on higher-value tasks. The solution produced quality-assured Excel outputs for Tableau and delivered the following model results:

    * Transaction Type (multi-class classification): F1-score of 79.64% (trained on 800+ labels, 9 classes).
    * Transaction Occurrence (binary classification): F1-score of 84.78% (trained on 500+ labels).
    * Group Presence (binary classification): F1-score of 90% (varies based on group label size).

## Data Cleansing Notebook (December 2018 – June 2022)

* **Description**: Developed a Python-based tool for cleaning and parsing geospatial and time-series data.
* **Technologies Used**: Python
* **Impact**: Delivered a user-friendly Jupyter notebook using ipywidgets and JavaScript, saving analysts 20% of their time by automating data cleaning tasks previously done manually in Excel.

## Automated Report Entity Extraction Notebook (October 2021 – January 2022)

* **Description**: Automated script utilizing spaCy to extract entities from reports, reducing manual data entry.
* **Technologies Used**: Python (Regex, spaCy, Pandas), Bash Scripting
* **Impact**: Saved analysts ~60 hours/month by automating data extraction and producing a QA/QC spreadsheet for reporting.

## GitHub Repository Transfer Script (July 2021 – October 2021)

* **Description**: Developed a script for automating the transfer of GitHub repositories between internal GitHub Enterprises.
* **Technologies Used**: Batch/Shell Scripting, Git, Hub
* **Impact**: Eliminated manual repository transfers, maintaining commit history, tags, and branches, thereby saving time and increasing process efficiency.

## Geocleaner Library (February 2020 – June 2021)

* **Description**: Modularized common methods for handling geospatial data, supporting multiple file formats.
* **Technologies Used**: Python (Pandas, NumPy, lxml, GeoJSON, Shapely, pytest)
* **Impact**: Deployed to internal Anaconda Enterprise via Jenkins, with 400+ downloads, supporting various internal Python libraries and projects.

## Time Converter Graphical User Interface (March 2020 – August 2020)

* **Description**: Developed a user interface for converting timestamps and local timezones.
* **Technologies Used**: Python (datetime, pytz, PySimpleGUI), Jenkins
* **Impact**: Deployed via Anaconda Enterprise, with 50+ downloads, saving stakeholders time in timezone conversion when other resources were unavailable.

## Data Query Graphical User Interface (December 2019 – August 2020)

* **Description**: Created a UI to query an internal API for advertising data, providing a streamlined data access solution.
* **Technologies Used**: Python (Pandas, PySimpleGUI, pytest), Jenkins
* **Impact**: With 350+ downloads, this tool allowed stakeholders to query geospatial data, receiving agency recognition for advanced analytics.

## Clean Database Library (March 2019 – September 2019)

* **Description**: Developed a Python library to clean and update an internal PostgreSQL database, integrating quality checks.
* **Technologies Used**: Python (Pandas, NumPy, psycopg2)
* **Impact**: Deployed to Anaconda Enterprise via Jenkins, with 50+ downloads, facilitating a major database cleanup and supporting the ingestion of new data.
