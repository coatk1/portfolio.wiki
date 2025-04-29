# portfolio
A portfolio of professional projects

## Python Library for Multiple APIs (August 2023 – Present)

* **Description**: This project allows data scientist, across the Intelligence Community (IC), to efficiently query against application programming interfaces (APIs) and web pages, which ensures consistency in how data scientist collate the full range of counter-terrorism data including reporting.
* **Technologies Used**: Python’s pandas, beautifulsoup, lxml, pypdf2, pytest
* **Impact**: This project was deployed to an internal Anaconda Enterprise via Jenkins. With over 30 downloads this project has been utilized by data scientist across the intelligence community.

## Python Request Library for Handling User Certificates (August 2023 – Present)

* **Description**: This project is a deployed Python package for handling user certificates on the customer site for querying APIs. This project enhances data scientist, across the Intelligence Community (IC), the ability to make requests to a variety of APIs which utilizes different user certificates.
* **Technologies Used**: Python’s pandas, pyopenssl, urllib3, pytest
* **Impact**: This project was deployed to an internal Anaconda Enterprise via Jenkins. With over 30 downloads this project has been installed and imported by other internal Python libraries, packages, and projects.

## Encrypted Mobile Applications (April 2024 – December 2024)

* **Description**: This project utilized Name Entity Recognition and a custom BERT cased model to determine groups of interest and their use of encrypted mobile applications mentioned in internal reporting and to get the total amounts of their co-occurrences for each group and each application.
* **Technologies Used**: Python’s pandas, regex, beautifulsoup, spaCy, scikit-learn, transformers, pytorch, matplotlib, seaborn
* **Impact**: This project produced an excel spreadsheet of the counts between the group of interest and the encrypted mobile application mentioned in each report, within 25 tokens of each other, and provided pivot tables to get the totals for both. We created a custom BERT base cased model, with a token classification head and a pooled head, to train on common name applications (i.e., Signal, Session, Conversation, etc.) to prevent false positives from text in internal reporting. The token classification head would predict where the application is within the sentence, while the pooled head (binary) would predict if the application is in the sentence. The data produced from this project will feed into the production report for the year of 2023.

## Finance Ledger (February 2023 – December 2024)

* **Description**: This project utilized Name Entity Recognition to extract financial transactions from web-based text reporting, to create an excel spreadsheet that is ingested into Tableau for visualization. This project saved intelligence analyst time from searching internal reports and manually copying/ pasting relevant data to an excel spreadsheet. This project extends the concept of Automated Report Entity Extraction Notebook project where we also use S-BERT to train a Support Vector Classifier model on such transactions.
* **Technologies Used**: Python’s pandas, regex, beautifulsoup, spaCy, scikit-learn, transformers, pytorch, matplotlib, seaborn
* **Impact**: In the form of a Jupyter notebook, this script saved analyst ~80 hours/ month from manual data entry and produced a spreadsheet for quality assurance and quality control (QA/QC). We trained several support vector classifier models;

    * Transaction type multi-class classification model has an f1-score of 79.64% trained on over 800 labels with 9 classes. This model predicts the type of financial transaction.
    * Transaction possibility binary classification model has an f1-score of 84.78%, trained on over 500 labels. This model predicts if the transaction was aspirational or if it actually occurred.
    * Group presence binary classification model has an f1-score of over 90%, however this varies depending on the label size of the specified group. This model determines if a specific group is mentioned in text, to further reduce training times on non-relevant text.

## Data Cleansing Notebook (December 2018 – June 2022)

* **Description**: Frequently using Python to clean data types such as dates, times, text, and geospatial data.
* **Technologies Used**: Python
* **Impact**: Deliver a UI friendly Jupyter notebook via ipywidgets and JavaScript, for analyst to run on their local machine that cleans and parses the data. This notebook saves analyst 20% of their time from manually cleaning data in Microsoft Excel.

## Automated Report Entity Extraction Notebook (October 2021 – January 2022)

* **Description**: An automated script that utilizes spaCy to extract relevant entities from reporting, which saves analyst 38% of their time from searching internal reports and manually copy/paste relevant data to an excel spreadsheet.
* **Technologies Used**: Python’s regex, spacy, pandas; Bash Scripting
* **Impact**: Deployed in the form of a Jupyter notebook, this script saved analyst ~60 hours/ month from manual data entry and produced a spreadsheet for QA/QC.

## GitHub Repository Transfer Script (July 2021 – October 2021)

* **Description**: This project was a simple script for automatically transferring GitHub repositories amongst two different internal GitHub Enterprises.
* **Technologies Used**: Batch and Shell Scripting, Git, Hub
* **Impact**: This script saved data scientist time from manually moving each repository to another internal GitHub Enterprise. This script also maintains all git commit history, tags, and branches when transferring.

## Geocleaner Library (February 2020 – June 2021)

* **Description**: This project was an effort to modularize common methods for handling geospatial data; readings in multiple file types (csv, geojson, kml/kmz, shape files), converting latitude/ longitude, geohashes, and well-known-text.
* **Technologies Used**: Python’s pandas, numpy, lxml, geojson, geohash2, shapely, simplekml, pytest
* **Impact**: This project was deployed to an internal Anaconda Enterprise via Jenkins. With over 400 downloads this project has been installed and imported by other internal Python libraries, packages, and projects, including Data Query Graphical User Interface.

## Time Converter Graphical User Interface (March 2020 – August 2020)

* **Description**: This project was an effort for providing a user interface that easily converts timestamps as well as local timezones.
* **Technologies Used**: Python’s datetime, pytz, pysimplegui; Jenkins
* **Impact**: This project was deployed to an internal Anaconda Enterprise Navigator via Jenkins. With over 50 downloads, this saved stakeholders time from manually searching and converting a specific city/country timezone when other resources were unavailable.

## Data Query Graphical User Interface (December 2019 – August 2020)

* **Description**: This project was an effort to create a user interface to query an internal API for advertising data.
* **Technologies Used**: Python’s pandas, pysimplegui, pytest; Jenkins
* **Impact**: This project was deployed to an internal Anaconda Enterprise Navigator via Jenkins. With over 350 downloads, this tool allowed stakeholders to be able to query verbose geospatial data and received an achievement award for advance analytics.

## Clean Database Library (March 2019 – September 2019)

* **Description**: This project was an effort to clean and update an internal postgeSQL database; by running a series of quality checks against the database and external APIs.
* **Technologies Used**: Python’s pandas, numpy, psycopg2
* **Impact**: This project was deployed to an internal Anaconda Enterprise via Jenkins. With over 50 downloads, this project assisted in a massive cleanup with the database as well as becoming the foundation for newly ingested data into the database.
