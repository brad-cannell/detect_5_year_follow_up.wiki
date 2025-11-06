## Data Use

The analysis scripts use several pre-cleaned, protected datasets. These fall into three main categories:

1.  **Primary Analysis Datasets:** These are the main record-level and subject-level datasets used for the majority of analyses in files `analysis_01_` through `analysis_05_`.
2.  **Comparative Datasets:** These files contain data from previous studies (Pilot and 1-Year) and are used in `analysis_02_response_patterns.qmd` for comparison.
3.  **RPPR Datasets:** These are cleaned, disaggregated files used by `reporting_01_rppr_demos.qmd` to generate specific demographic reports.

---

## Access and Permissions

These datasets contain Protected Health Information (PHI) and proprietary information; they are **not** publicly available.

All data is securely stored on the research group's SharePoint site. Access is restricted to users who have received the necessary IRB approval for this project.

To request access to the data, IRB-approved users must contact:
**Brad Cannell (brad.cannell@tcu.edu)**

---

## SharePoint Data Locations

The analysis scripts are built to load data from a `data` folder located in the project's root directory. This `data` folder mirrors the project's data repository on SharePoint.

After receiving access, you can find all required data within the following base path on SharePoint:
`Shared Documents/DETECT R01 2018/02 Shared Folders/DETECT Follow-up Interview Data Shared/data/`

The specific files used by the analysis scripts are located in sub-folders within that base path:

#### Primary Analysis Datasets (Used in `analysis_01` - `analysis_05`)

* `.../data/cleaned_rds_files/analysis/medstar_01_record-lvl.rds`
* `.../data/cleaned_rds_files/analysis/medstar_02_subj-lvl.rds`

#### Comparative Datasets (Used in `analysis_02`)

* `.../data/prev_data/prev_dt_resp_pattern_pilot.csv`
* `.../data/prev_data/prev_dt_resp_pattern_1year.csv`

#### RPPR Datasets (Used in `reporting_01`)

* `.../data/cleaned_rds_files/participant_import.rds`
* `.../data/cleaned_rds_files/consent_import.rds`
* `.../data/cleaned_rds_files/sociodemographic_information_import.rds`
* `.../data/cleaned_rds_files/record_linkage/maps/02_medstar-keys-to-id_ms.rds`

---

## How to Use the Data in a Cloned Repository

This codebase is designed to run the full analysis pipeline, but it **does not** include the data itself. The scripts use the `here` R package, which requires the `data` folder to be located in the project's root directory.

To run the analysis on your local, cloned version of this repository:

1.  **Clone the Repository:** First, clone this repository to your local machine.
2.  **Obtain Data:** Contact Dr. Brad Cannell to gain access to the project's SharePoint site.
3.  **Download the `data` Folder:** Download the *entire* `data` folder from the SharePoint base path listed above.
4.  **Place Data Folder:** Place the downloaded `data` folder into the root directory of your cloned project. The scripts will then be able to locate all necessary files.