# **Data Access and Use**

This project uses two primary, protected datasets for its analysis:

1.  **DETECT Follow-up Interview (MedStar) Data:** This dataset includes participant demographic information, interview responses, and observational measures collected for the DETECT study.
2.  **Adult Protective Services (APS) Data:** The primary file used for this analysis is **`Clients.xlsx`**, which contains client-level records from APS.

## **Access and Permissions**

These datasets contain **Protected Health Information (PHI)** and proprietary information; they are **not publicly available**.

All data is securely stored on the research group's **SharePoint** site. Access is restricted to users who have received the necessary IRB approval.

To request access to the data, IRB-approved users must contact:
**Brad Cannell (brad.canell@tcu.edu)**

## **SharePoint Data Locations**

After receiving access, you can find the data and corresponding documentation in the following SharePoint locations. All paths are relative to the root SharePoint site (`sites/SPHDETECT-RPC/`).

* **Primary Data Folder:**
    `Shared Documents/DETECT R01 2018/02 Shared Folders/DETECT Follow-up Interview Data Shared/data/`

* **APS Data:**
    The main APS data file (`Clients.xlsx`) is located at:
    `.../DETECT Follow-up Interview Data Shared/data/DETECT Shared with APS/Clients.xlsx`

* **MedStar (DETECT FU) Data:**
    The MedStar records were originally from Filemaker Pro. The raw data files used for import are stored in the primary data folder.

* **Data Notes & Documentation:**
    Detailed notes and documentation for all datasets are located in the task notes folder:
    `.../DETECT Follow-up Interview Data Shared/data/notes_documents/`
    * APS Data Notes: `notes_00_data_aps.docx`
    * MedStar Data Notes: `notes_00_data_medstar.docx`

## **How to Use the Data in a Cloned Repository**

This codebase is designed to run the full data management and analysis pipeline, but it **does not include the data itself**. The scripts expect the raw data files to be placed in specific locations within the project's directory structure that mirror the SharePoint paths.

To run the pipeline on your local, cloned version of this repository:

1.  **Clone the Repository:** First, clone this repository to your local machine.
2.  **Obtain Data:** Contact Dr. Brad Cannell to gain access to the raw data files on SharePoint.
3.  **Place Data Files:** After downloading the data, you must place the files in the correct local paths *relative to the project's root directory* so the scripts can find them.

    * **APS Data:** The main APS file must be placed at:
        `[project_root]/data/DETECT Shared with APS/Clients.xlsx`
    * **MedStar Data:** The raw MedStar data (e.g., Filemaker Pro exports) must be placed in the locations expected by the initial import scripts in the `data_management/` folder (such as `data_01_participant_import.qmd`).

4.  **Run the Pipeline:**
    * Once the raw data is in the correct location, you can run the data management pipeline.
    * Execute the scripts in the `data_management/` folder, generally in numerical order.
    * These initial scripts will clean the raw data and save new, cleaned `.rds` files (like `participant_import.rds` and `aps_00_clean.rds`) into the `/data/cleaned_rds_files/` directory.
    * All subsequent scripts, including those in the `unique_person_identification/` and `analysis/` folders, are built to automatically load these cleaned `.rds` files from that location. You do not need to move the `.rds` files.