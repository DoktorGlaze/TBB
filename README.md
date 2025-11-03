# Diversity and Equality Analyzer in IT Job Ads

## Overview

This Streamlit application leverages data from JobTechDev to enhance diversity and equality within the IT industry by scrutinizing job advertisements from "Platsbanken", the Swedish Public Employment Service. It highlights words that could inadvertently dissuade diverse applicants and provides a visual analysis of these terms' prevalence over time and across various IT roles. The app aims to foster more inclusive job advertisements by suggesting alternative, more welcoming language.

## Features

- Data-Driven Insights: Utilizes authentic job ad data from "Platsbanken" to analyze trends and language use in the IT sector.
- Interactive Visualizations: Offers dynamic word clouds and charts to depict the frequency and context of specific words within job ads.
- Customized Filtering: Allows users to refine data by publication date and job category, enabling targeted analysis.
- Inclusive Language Suggestions: Proposes rephrased job ad content using ChatGPT API to promote a more diverse and inclusive applicant pool.

## Getting started

Prerequisites

- Python 3.10+ and pip

Setup

1. Create a copy of the sample environment file in the project root:

   - Copy `.env.sample` to `.env` in the repository root and edit it:
     OPENAI_API_KEY="your_openai_api_key_here"

   - Important: Do not commit `.env` to version control. Add it to `.gitignore` if it's not already ignored.

2. Install Python dependencies:

   ```bash
   pip install -r Data/requirements.txt
   ```

Running the app

- Start the Streamlit application from the project root. Example entry points included in this repo:

  ```bash
  streamlit run Data/MyDataApp.py
  ```

Notes

- The code (for example `Data/data_methods.py`) loads environment variables from the project root `.env` (via `dotenv`), so the `.env` file must be placed in the repository root for the OpenAI key to be discovered.
