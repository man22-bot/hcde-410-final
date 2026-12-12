# HCDE 410 Final Project

## 1. Project Overview
This project investigates the following research question:

**Before the COVID-19 pandemic, how did public schools in rural locales differ from schools in city locales in technology access and reported use of online instructional resources?**

Using the NCES FRSS 110 dataset from the 2019–20 school year, this project compares City and Rural public schools across four measures: instructional-area internet reliability, internet connectivity and speed problems, provision of take-home technology, and use of online supplemental instructional materials. This research explores potential differences in school technology resources and what they may mean for students' opportunities to engage with digital learning.

## 2. How to Run the Project
1. Clone or download this repository.
2. Open `Final Submission.ipynb` in Jupyter Notebook or JupyterLab.
3. Ensure the required Python packages are installed:
   - pandas
   - numpy
   - matplotlib
   - pypdf
Python standard-library modules used include `zipfile`, `io`, `os`, and `re`. These do not require separate installation.
4. Make sure the dataset is downloaded and placed in the location specified in the notebook.
5. Run the notebook cells from top to bottom, following the sections in order:
   1. Introduction / Motivation
   2. Background / Related Work
   3. Research Questions
   4. Methodology
   5. Findings
   6. Discussion (Limitations & Implications)
   7. Conclusion
   8. References.

## 3. Data Sources
**National Center for Education Statistics (NCES), FRSS 110: 2019–20 Public School Use of Educational Technology for Instruction**

- Source (Summary Tab): https://nces.ed.gov/use-work/dataset/public-use-data-files-and-documentation-frss-110-2019-20-public-school-use-educational-technology
- Download date: November 2026
- Dataset: Public-use data file
- License/Terms of Use (Data profile information Tab): https://nces.ed.gov/use-work/dataset/public-use-data-files-and-documentation-frss-110-2019-20-public-school-use-educational-technology

This dataset provides school-level survey responses about public schools' use of educational technology for instruction during the 2019–20 school year.

## 4. Data Availability
The FRSS 110 dataset and its accompanying documentation are not included in this repository. To run the notebook, download the following files from the NCES source linked above:
- `2022011_FRSS_PUF_DAT.zip`
- `LayoutPUF.pdf`
- `Technical_NotesPUF.pdf`
Place all three files inside a folder named `data` in the project directory.

These files are excluded from version control through `.gitignore` and are not redistributed in this repository.

## 5. License
Please refer to the License file for information about the licensing of this project's code and materials. The dataset remains subject to the original NCES terms of use.

## 6. AI Use
GPT-6 was used as a supplementary tool during the project to:
- Refine the research question and identify relevant datasets and background sources.
- Organize the notebook according to the project rubric.
- Assist with data loading, calculations, and survey-weighted estimates using the jackknife approach.
- Explore visualization options, create charts, and interpret preliminary findings.
- Identify potential limitations and improve the clarity of written sections.
- Draft and revise project documentation, including this README and the LICENSE file.
All research decisions, data analysis, interpretations, and final project content were reviewed and revised by the author.