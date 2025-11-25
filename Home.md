# portfolio
A portfolio of professional projects

## Python Library for Multi-Source API Querying (August 2023 – Present)

* **Description**: Designed and developed, a custom Python library enabling data scientists across the Intelligence Community (IC) to efficiently query and standardize data retrieval from multiple APIs and web sources. This project addresses widespread code redundancy by providing a unified, modular framework where each agency’s API is encapsulated as a Python class with endpoint-specific query methods.
* **Technologies Used**: Python, pandas, beautifulsoup4, lxml, pypdf2, pytest
* **Impact**: Deployed via Jenkins to an internal Anaconda Enterprise repository; adopted by multiple IC teams with over 250 downloads, improving efficiency, consistency, and collaboration in data analysis.

## Python Request Library for User Certificates API Requests (August 2023 – Present)

* **Description**: Developed a custom Python library enabling data scientists across the Intelligence Community (IC) to seamlessly use system certificates for secure API and web requests. Standardizes and streamline authentication with diverse internal APIs, addressing the inefficiency and inconsistency of managing user certificates.
* **Technologies Used**: Python, pyopenssl, requests, urllib3, pytest
* **Impact**: Packaged and deployed via Jenkins to an internal Anaconda Enterprise repository with over 800 downloads, supporting other Python libraries, projects, and IC teams.

## Attack Database Text Classification (May 2025 – June 2025)

* **Description**: Developed machine learning models to identify whether multi-source text reports described the same violent event using ~12,000 labeled pairs with 14 features (text embeddings, date, location, and other event-specific attributes), improving model performance in a competitive evaluation for both accuracy and efficiency.
* **Technologies Used**: Python, scikit-learn (LinearSVC, KNN, CalibratedClassifierCV, Pipelines, GridSearchCV), NumPy, pandas, matplotlib, seaborn
* **Impact**: Built and optimized Linear SVC and KNN models using scikit-learn Pipelines, StratifiedKFold cross-validation, StandardScaler, permutation feature importance, and GridSearchCV for hyperparameter tuning. Visualized performance with learning curves, ROC curves, and AUC metrics to select the optimal thresholds. Achieved F1-scores of 80% (Linear SVC) and 75% (KNN). Both models were incorporated into an ensemble to train a database of over 1 million records, delivering high accuracy and computational efficiency for large-scale text classification, where AI models like Claude would be too slow.

## Encrypted Mobile Applications Model (April 2024 – December 2024)

* **Description**: Developed an NLP system to extract entities from internal intelligence reports, identify groups of interest, and quantify co-occurrences with encrypted mobile applications. Provided a standardized, accurate method to detect mentions of encrypted apps in reporting and reduces false positives caused by ambiguous terms (e.g., Signal, Session, Conversation).
* **Technologies Used**: Python, pandas, regex, beautifulsoup4, spaCy, scikit-learn, transformers, PyTorch, matplotlib, seaborn
* **Impact**: Implemented a dual-head BERT-cased model—token classification for locating application mentions within sentences and pooled (binary) classification for sentence-level detection. Combined with spaCy-based entity recognition and regex matching within a 25-token window. Generated Excel outputs with co-occurrence counts and pivot tables for reporting. Produced structured datasets feeding into a 2023–2024 production report, supporting the analysis of groups of interest communications via encrypted applications. Written a Technical Analysis Report of our findings and technical methodology.

## Finance Ledger (February 2023 – December 2024)

* **Description**: Developed a NER pipeline to extract financial transactions from web-based intelligence reports and automate the creation of Excel outputs for Tableau visualization. This solution extended the **Automated Report Entity Extraction** project by integrating S-BERT embeddings with Support Vector Classifier (SVC) models for transaction classification.
* **Technologies Used**: Python, pandas, regex, beautifulsoup4, spaCy, scikit-learn, transformers, PyTorch, matplotlib, seaborn
* **Impact**: This solution eliminated approximately 80 hours of manual data entry per month by automating extraction and classification, enabling intelligence analysts to concentrate on higher-value tasks. It generated quality-assured Excel outputs for Tableau and delivered the following model results:

    * Transaction Type (multi-class SVC): F1-score of 79.64% (trained on 800+ labels, 9 classes).
    * Transaction Occurrence (binary SVC): F1-score of 84.78% (trained on 500+ labels).
    * Group Presence (binary SVC): F1-score of 90% (varies based on group label size).

## Data Cleansing Notebook (December 2018 – June 2022)

* **Description**: Developed a Python-based tool for cleaning and parsing geospatial and time-series data.
* **Technologies Used**: Python, Jupyter
* **Impact**: Delivered a user-friendly Jupyter notebook using ipywidgets and JavaScript, saving analysts 20% of their time by automating data cleaning tasks previously done manually in Excel.

## Automated Report Entity Extraction Notebook (October 2021 – January 2022)

* **Description**: Automated script utilizing spaCy to extract entities from reports, reducing manual data entry.
* **Technologies Used**: Python, regex, spacy, pandas; Bash Scripting
* **Impact**: Saved analysts 38% of time spent (~60 hours/month) from manual searching and data entry by automating data extraction and producing a QA/QC spreadsheet for reporting.

## GitHub Repository Transfer Script (July 2021 – October 2021)

* **Description**: Developed a script for automating the transfer of GitHub repositories between internal GitHub Enterprises.
* **Technologies Used**: Batch and Shell Scripting, Git, Hub
* **Impact**: Eliminated manual repository transfers, maintaining commit history, tags, and branches, thereby saving time and increasing process efficiency.

## Geocleaner Library (February 2020 – June 2021)

* **Description**: Modularized common methods for handling geospatial data, supporting multiple file formats (csv, geojson, kml/kmz, shape files), converting latitude/ longitude, geohashes, and well-known-text.
* **Technologies Used**: Python, pandas, numpy, lxml, geojson, geohash2, shapely, simplekml, pytest
* **Impact**: Deployed to internal Anaconda Enterprise via Jenkins, with 400+ downloads, supporting various internal Python libraries and projects, including **Data Query Graphical User Interface**.

## Time Converter Graphical User Interface (March 2020 – August 2020)

* **Description**: Developed a user interface for converting timestamps and local timezones.
* **Technologies Used**: Python, datetime, pytz, pysimplegui; Jenkins
* **Impact**: Deployed via Anaconda Enterprise Navigator, with 50+ downloads, saving stakeholders time in timezone conversion when other resources were unavailable.

## Data Query Graphical User Interface (December 2019 – August 2020)

* **Description**: Created a UI to query an internal API for advertising data, providing a streamlined data access solution.
* **Technologies Used**: Python, pandas, pysimplegui, pytest; Jenkins
* **Impact**: With 350+ downloads, this tool allowed stakeholders to query geospatial data, receiving agency recognition for advanced analytics. This project was deployed to an internal Anaconda Enterprise Navigator via Jenkins.

## Clean Database Library (March 2019 – September 2019)

* **Description**: Developed a Python library to clean and update an internal PostgreSQL database, integrating quality checks.
* **Technologies Used**: Python, pandas, numpy, psycopg2
* **Impact**: Deployed to Anaconda Enterprise via Jenkins, with 50+ downloads, facilitating a major database cleanup and supporting the ingestion of new data.
