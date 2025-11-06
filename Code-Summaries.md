# **Unique Person Identification Code Summaries**

The workflow for identifying unique individuals within and between the MedStar (DETECT FU Interview) and APS datasets involves probabilistic matching to link records that may belong to the same person but have different identifiers or typographical errors.

## **data\_01\_unique\_person\_fastlink\_detect\_fu\_data.qmd**

* **Purpose:** To conduct initial probabilistic matching on the MedStar (DETECT FU) participant data to identify unique people who may have different MedStar IDs.  
* **Process:**  
  1. Loads the participant dataset (participant\_import.rds).  
  2. Consolidates the 92,160 observations by grouping records with exact matches for first name, last name, DOB, sex, and address.  
  3. Filters this consolidated data to keep only the first chronological visit (visit\_no \== 1) for each person.  
  4. Prepares variables for matching by splitting the date of birth into year, month, and day, and extracting house number from the address.  
  5. Runs the fastLink function to find matches based on name, birth date components, sex, and house number.  
  6. Saves the probabilistic matching output as fast\_link\_output.rds.

## **data\_02\_unique\_person\_detect\_fu\_data.qmd**

* **Purpose:** To process the fastLink output from the previous file, manually review potential matches, and assign a final, verified unique\_id to each unique person in the MedStar (DETECT FU) dataset.  
* **Process:**  
  1. Loads the participant data and the fast\_link\_output.rds.  
  2. Filters the participant data for the first visit of each exact match to prepare for review.  
  3. Uses a custom function (fmr\_fastlink\_stack\_matches) to stack all potential matches into pairs.  
  4. Creates a flag column to automate the categorization of pairs (e.g., "Likely same", "Needs Manual Review") based on the similarity of names, DOB, address, phone, and timestamps.  
  5. Assumptions for manual review are defined to handle typos, nicknames, hyphenated names, DOB errors, and address variations (e.g., group homes).  
  6. Pairs flagged as "Needs Manual Review" are manually inspected, and a list of verified pairs is used to update their flags to "Likely same".  
  7. Uses the igraph package to treat all verified matches (both exact and probabilistic) as a network, clustering all connected records into groups.  
  8. Assigns a final unique\_id to each cluster.  
  9. Merges this unique\_id back into the full participant dataset and saves it as participant\_unique\_id.rds.

## **data\_unique\_person\_01\_aps\_01\_cleaning.qmd**

* **Purpose:** To perform extensive cleaning and preparation of the large APS "Clients.xlsx" dataset (568,562 observations) for subsequent fuzzy matching.  
* **Process:**  
  1. Loads the APS client data and supplementary verification files (USPS ZIP codes, Texas county list).  
  2. **Name Cleaning:** Standardizes text to lowercase, removes whitespace, and standardizes quotes. Values like "unknown" or "none" are set to NA. Nicknames, suffixes (Jr./Sr.), and titles (Mr./Dr.) are moved from name fields to a client\_notes column.  
  3. **Address Cleaning:**  
     * **Zip Codes:** Truncates 9-digit ZIPs to 5 digits and corrects leading zero errors.  
     * **States/Countries:** Identifies non-standard state codes (e.g., 'za', 'xd') and moves them to a new client\_country field (e.g., 'canada', 'mexico').  
     * **Cities:** Standardizes prefixes like "Ft" to "Fort" and "Mt" to "Mount".  
     * **Street Addresses:** Extracts PO Boxes to a client\_pobox field. Removes values indicating homelessness. Extracts secondary address parts (e.g., "Apt", "Unit", "Room") into separate ...scnd1\_type and ...scnd1\_val columns. Standardizes road types (e.g., "County Road" to "cr", "Farm to Market" to "ftm", "Highway" to "hwy").  
  4. **DOB Cleaning:** Splits the date of birth into client\_dob\_year, client\_dob\_month, and client\_dob\_day columns.  
  5. Saves the fully cleaned dataset as aps\_00\_clean.rds.

## **data\_unique\_person\_01\_aps\_02\_fl\_chunk\_generation.qmd**

* **Purpose:** To determine the optimal variables for fuzzy matching the large APS dataset and to split the data into manageable chunks for processing, due to computational limitations.  
* **Process:**  
  1. Loads the cleaned APS data (aps\_00\_clean.rds) and reduces it to 378,604 unique identifier combinations.  
  2. **Strategy Determination:**  
     * Attempts to run fastLink on the full dataset (and 50%/10% samples) stalled, proving the dataset was too large.  
     * A 10% sample using **partial matching** for string variables was successful.  
     * The final matching variables selected are: client\_first\_name, client\_last\_name, client\_street\_address (with partial matching) and client\_dob\_year, client\_dob\_month, client\_dob\_day, client\_zip\_code (numeric).  
     * A benchmark test on a 20% sample established a manual review threshold of 0.20-0.70.  
  3. **Chunking:**  
     * The data is divided into 7 chunks. Rows with missing identifiers (11.32% of data) are isolated into Chunks 3-6 to prevent skewing the main match.  
     * The remaining (complete) data is split into Chunk 1 and Chunk 2\.  
  4. fastLink is run separately on each of the 6 matchable chunks, and the outputs (e.g., aps\_01\_fl\_chunk\_1.rds) are saved.

## **data\_unique\_person\_01\_aps\_03\_fl\_chunk\_cleaning.qmd**

* **Purpose:** To perform manual verification and cleaning of the matched pairs *within* each of the 6 APS data chunks generated in the previous step.  
* **Process:**  
  1. Loads the 6 chunk-specific fastLink output files.  
  2. **Chunks 1 & 2 (Main Data):**  
     * Pairs are generated and reviewed. Pairs with probabilities between 0.20-0.70 are manually reviewed, as are pairs \>0.70.  
     * False matches (e.g., family members at the same address) are identified and added to a drop\_pairs list.  
     * A total of 3,858 pairs were kept for Chunk 1 and 3,483 for Chunk 2\.  
  3. **Chunks 3-6 (Data with Missing Values):**  
     * All non-self-to-self pairs are manually reviewed.  
     * 49 pairs are kept from Chunk 3 (missing names).  
     * 245 pairs are kept from Chunk 4 (missing address).  
     * No non-self-to-self pairs are kept from Chunks 5 (missing DOB) or 6 (missing multiple).  
  4. **ID Regeneration:** The stack\_ids function is re-run on the *filtered* pair lists for each chunk to create cleaned ID assignments.  
  5. Inconsistencies (e.g., one client\_id linked to multiple new IDs) are identified and resolved.  
  6. The final cleaned ID data for each chunk (e.g., aps\_02\_ids\_chunk\_1.rds) is saved.

## **data\_unique\_person\_01\_aps\_04\_fl\_chunk\_folding.qmd**

* **Purpose:** To merge, or "fold," the 6 cleaned APS chunks back into a single, comprehensive dataset, performing cross-chunk matching to create a final, unified aps\_id for the entire dataset.  
* **Process:**  
  1. Loads the 6 cleaned chunk ID files from the previous step.  
  2. **Chunk 1 \+ Chunk 2:** A fastLink is performed *between* Chunks 1 and 2\. Manual review reveals all 41,375 potential cross-matches are false. The chunks are merged by linking only identical client\_id values that appear in both, and assigning new sequential IDs to all others.  
  3. **Chunk (1+2) \+ Chunk 3:** fastLink is run between the merged chunk (1+2) and Chunk 3 (missing names), omitting name variables from the match. Review of 16,537 pairs finds only 8 valid matches. These are merged, and the remaining Chunk 3 IDs are assigned new sequential IDs.  
  4. **Chunk (1+2+3) \+ Chunk 4:** fastLink is run against Chunk 4 (missing address), omitting address variables. Review of 20,819 pairs finds 877 valid matches. These are merged, and the rest are assigned new IDs.  
  5. **Chunk (1-4) \+ Chunk 5 & 6:** fastLink is run against Chunk 5 (missing DOB) and Chunk 6 (missing multiple). All 9 pairs from Chunk 5 and 1,757 pairs from Chunk 6 are found to be false matches. All IDs from these chunks are assigned new sequential IDs.  
  6. **Chunk 7 (No Identifiers):** Is given new sequential IDs and added.  
  7. **Final QC:** A final check identifies 252 instances where a single case\_id is linked to multiple new aps\_id values. These are merged.  
  8. **Output:** The file saves the final 00\_map-aps\_id-to-client\_id.rds, which links the 378,418 original client\_id values to 370,958 final aps\_id values.

## **data\_unique\_person\_02\_ms-aps\_02\_fl\_cleaning.qmd**

* **Purpose:** To perform the final manual review of the *cross-set* fuzzy match between the MedStar (MS) and APS datasets, resolving conflicts and generating the final subject linkage maps.  
* **Process:**  
  1. Loads the fastLink output from the cross-set match (01\_cross\_id\_gen-fl\_out.rds), the packed data for APS and MedStar, and the within-set ID maps (aps\_id\_map, participant\_unique\_id.rds).  
  2. Generates 29,934 potential pairs linking APS and MedStar subjects.  
  3. **Manual Review:**  
     * Reviews 14,237 pairs in the 0.45-0.90 probability range. 14,146 are determined to be false matches and are dropped.  
     * Reviews 12,067 pairs in the \>0.90 range. 8,820 are determined to be false matches and are dropped.  
  4. **Conflict Resolution:**  
     * Identifies 87 cases where one within-set ID matches *multiple* IDs in the other dataset (e.g., 1 id\_ms matches 3 id\_aps values).  
     * This review uncovers failed matches *within* the original datasets (e.g., spouses, duplicates).  
     * Creates revise\_ms\_ids and revise\_aps\_ids tibbles to merge/split these problematic within-set IDs.  
     * These revisions are applied to the ms\_pack$df and aps\_pack$df data.  
  5. **Final Map Generation:**  
     * The pair list is filtered down to the 4,654 verified true matches.  
     * A final cross-set ID map (temp\_ids) is created based on these pairs.  
     * All remaining unmatched id\_ms and id\_aps values are added to the map with new, unique cross-set id values.  
     * Final point-fixes for spousal mismatches in the MedStar data are applied.  
  6. **Output:** Saves three maps:  
     * 01\_aps-client\_id-to\_id-aps.rds (APS within-set map).  
     * 02\_medstar-keys-to-id\_ms.rds (MedStar within-set map).  
     * 03\_aps\_to\_ms-subject-links.rds (The final cross-set map linking id\_aps to id\_ms).

# **Analysis Code Summaries**

The /analysis/ directory contains six Quarto (.qmd) files that perform the complete statistical analysis for the DETECT 5-year follow-up study. These files are structured to load cleaned MedStar and APS data, process it using custom R functions, and conduct a series of sequential analyses. The analyses cover participant demographics, screening tool response patterns, statistical agreement between different outcomes, temporal trends over the study period, and the generation of final consort diagrams and demographic reports.

## **analysis\_01\_demographics.qmd**

* **Purpose:** To perform the initial demographic analysis of the MedStar 5-year follow-up data and examine associations between demographics and key screening outcomes.  
* **Process:**  
  1. Loads R packages (tidyverse, here) and custom R functions (e.g., get\_cont\_summary, get\_cat\_summary, get\_chi\_fisher).  
  2. Loads the medstar\_01\_record-lvl.rds and medstar\_02\_subj-lvl.rds datasets.  
  3. Defines the plot-saving path and sets the value order for sex, race, and ethnicity lists for tables.  
  4. **Table 1.1 (Response-Level):** Analyzes overall demographics (Age, Sex, Race, Ethnicity) at the response level, comparing them to US Census data using Chi-Square tests.  
  5. **Table 1.2 (Subject-Level):** Repeats the analysis for overall demographics at the subject level.  
  6. **Tables 1.3-1.4 (By Screening):** Analyzes demographics comparing screened vs. not-screened groups at both response and subject levels, using T-Tests/Wilcox Rank-Sum for age and Chi-Square for categorical data.  
  7. **Tables 1.5-1.6 (By Result):** Analyzes demographics comparing positive vs. negative screen results at both response and subject levels.  
  8. **Tables 1.7-1.10 (By Intent):** Analyzes demographics based on recorded intent to report, first for all screenings (Tables 1.7-1.8) and then stratified by positive (Table 1.9) and negative (Table 1.10) screenings.  
  9. **Tables 1.11-1.16 (By Intake):** Analyzes demographics based on a matched APS intake, stratified by reporter type (Any, EMS Possible, EMS Explicit) at both response and subject levels.  
  10. **Tables 1.17-1.32 (By Investigation):** Analyzes demographics based on matched APS investigation dispositions. This is done for response-level and subject-level, using both broad (30-day) and exact (case open) matching, and both aggregate and "best" disposition logic.  
  11. Cleans up the R environment.

## **analysis\_02\_response\_patterns.qmd**

* **Purpose:** To analyze the specific response patterns (e.g., "Yes," "No," "UTA") for each item on the DETECT-Tool.  
* **Process:**  
  1. Loads R packages (tidyverse, here, janitor) and custom functions (e.g., get\_dt\_resp\_pattern, get\_dt\_rp\_chi\_fisher).  
  2. Loads the medstar\_01\_record-lvl.rds and medstar\_02\_subj-lvl.rds datasets.  
  3. Loads comparison data: prev\_dt\_resp\_pattern\_pilot.csv and prev\_dt\_resp\_pattern\_1year.csv, processing them to add formatted text columns.  
  4. Defines the order for DETECT-Tool items (dt\_item\_list).  
  5. **Table 2.1:** Calculates and displays the overall response patterns for all screened records using the get\_dt\_resp\_pattern function.  
  6. **Tables 2.2-2.4 (Pilot Comparison):** Compares the current data to the Pilot study data, calculating Chi-Square statistics for item completion (Table 2.2), response patterns (Table 2.3), and "Only Yes" rates (Table 2.4).  
  7. **Tables 2.5-2.7 (1-Year Comparison):** Repeats the comparison against the 1-Year study data, analyzing item completion (Table 2.5), response patterns (Table 2.6), and "Only Yes" rates (Table 2.7).  
  8. **Table 2.8 (By Result):** Subsets the data into positive (screen\_pos) and negative (screen\_neg) screenings and compares the item completion patterns between them.  
  9. **Tables 2.9-2.11 (By Intent \- All):** Subsets data by intent to report (intent\_pos, intent\_neg) for all screenings, then compares item completion (Table 2.9), response patterns (Table 2.10), and "Only Yes" patterns (Table 2.11).  
  10. **Tables 2.12-2.14 (By Intent \- Positive):** Repeats the intent-to-report comparison, but only for *positive* screenings.  
  11. **Tables 2.15-2.16 (By Intent \- Negative):** Repeats the intent-to-report comparison, but only for *negative* screenings.  
  12. Cleans up the R environment.

## **analysis\_03\_agreement.qmd**

* **Purpose:** To measure the statistical agreement between different binary outcome variables, such as a positive screening and a subsequent APS intake.  
* **Process:**  
  1. Loads R packages (tidyverse, here, irr) and custom functions (e.g., get\_twox\_logical\_table, get\_agreement\_stats\_table).  
  2. Loads the medstar\_01\_record-lvl.rds (and drops duplicates) and medstar\_02\_subj-lvl.rds datasets.  
  3. **Table 3.1 (Result vs. Intent):** Defines variables for dt\_positive and dt\_aps\_reported, creates a 2x2 agreement table, and calculates agreement statistics.  
  4. **Tables 3.2-3.5 (Result vs. APS Determination):** Sequentially compares dt\_positive to APS determinations using four different matching logics: Broad/Aggregate (Table 3.2), Broad/"Best" (Table 3.3), Exact/Aggregate (Table 3.4), and Exact/"Best" (Table 3.5).  
  5. **Tables 3.6-3.8 (Result vs. APS Intake):** Sequentially compares dt\_positive to the presence of a matched APS intake, using three reporter type definitions: Any (Table 3.6), EMS Possible (Table 3.7), and EMS Explicit (Table 3.8).  
  6. **Tables 3.9-3.11 (Intent vs. APS Intake):** Sequentially compares dt\_aps\_reported to the presence of a matched APS intake, again using the three reporter type definitions: Any (Table 3.9), EMS Possible (Table 3.10), and EMS Explicit (Table 3.11).  
  7. **Tables 3.12-3.15 (Intent vs. APS Determination):** Sequentially compares dt\_aps\_reported to APS determinations using the same four matching logics as in step 4 (Broad/Aggregate, Broad/"Best", Exact/Aggregate, Exact/"Best").  
  8. Cleans up the R environment.

## **analysis\_04\_temporal\_trends.qmd**

* **Purpose:** To analyze and visualize how screening behaviors, response patterns, and APS matching outcomes changed over time during the 5-year study.  
* **Process:**  
  1. Loads R packages (tidyverse, here, ggplot2, patchwork) and custom R functions (e.g., get\_freq\_grouped).  
  2. Loads the medstar\_01\_record-lvl.rds dataset.  
  3. Defines the plot-saving path and sets extensive value/label lists for plots (e.g., sex\_val\_list, dt\_item\_list, aps\_dispo\_labels).  
  4. Creates a "study month" variable in the ms\_records dataframe.  
  5. Calculates monthly screening completion rates and plots them (Figure 4.1).  
  6. Plots screening results (counts and rates) by month (Figures 4.2-4.4).  
  7. Calculates monthly frequencies for all DETECT-Tool items for *all responses* (including non-screened).  
  8. Plots item completion rates (Figure 4.5) and item-level response patterns (Figures 4.6-4.8) for all responses.  
  9. Recalculates monthly frequencies, this time for *all screenings* (excluding non-screened).  
  10. Plots item completion rates (Figure 4.9) and item-level response patterns (Figures 4.10-4.12) for all screenings.  
  11. Calculates and plots "Yes (Only Yes)" rates by month (Figures 4.13-4.16).  
  12. Calculates monthly reporting intent frequencies, stratified by screening result (All, Positive, Negative), and plots them (Figure 4.17).  
  13. Calculates monthly APS intake frequencies, stratified by screening result (Figure 4.18) and by reporting intent (Figure 4.19).  
  14. Calculates monthly APS investigation disposition frequencies, stratified by screening result (Figures 4.20-4.23) and by reporting intent (Figures 4.24-4.27).  
  15. Cleans up the R environment.

## **analysis\_05\_consort\_diagrams.qmd**

* **Purpose:** To create a series of CONSORT (Consolidated Standards of Reporting Trials) flow diagrams that visually represent the flow of participants (at both the record and subject level) through the study.  
* **Process:**  
  1. Loads R packages (tidyverse, here, consort, ggplot2, patchwork) and the informative\_df\_import function.  
  2. Loads the medstar\_01\_record-lvl.rds and medstar\_02\_subj-lvl.rds datasets.  
  3. Defines the plot-saving path.  
  4. Creates a record\_df by reformatting the record-level data, creating a resp\_key, and defining exclusion/arm variables (e.g., screenings, record\_exclusion, screen\_result, window\_match) for the consort package.  
  5. Creates a subj\_df by reformatting the subject-level data in a similar manner.  
  6. **Response-Level Diagrams (Figures 5.1-5.6):** Uses the consort::consort\_plot function on record\_df to generate and save diagrams for: Reporting Intent (Fig 5.1), Broad-Match APS (Aggregate/Best) (Fig 5.2-5.3), Exact-Match APS (Aggregate/Best) (Fig 5.4-5.5), and APS Intake (Fig 5.6).  
  7. **Subject-Level Diagrams (Figures 5.7-5.12):** Repeats the process using subj\_df to generate and save subject-level diagrams for the same set of outcomes.  
  8. Cleans up the R environment.

## **reporting\_01\_rppr\_demos.qmd**

* **Purpose:** To extract, process, and format demographic data from multiple sources to create summary tables suitable for the project's Research Performance Progress Report (RPPR).  
* **Process:**  
  1. Loads R packages (dplyr, stringr, here, readr).  
  2. Imports EMR data (participant\_import.rds), consent data (consent\_import.rds), sociodemographic data (sociodemographic\_information\_import.rds), and record linkage data (02\_medstar-keys-to-id\_ms.rds).  
  3. Joins the four data sources into a single joined\_df.  
  4. Creates all\_records by filtering for consented participants and transforming variables (e.g., race\_sode, hispanic\_sode) into RPPR-standard categories (Race, Ethnicity, Sex, Age.Unit, Age).  
  5. Creates single\_subj\_records by deduplicating all\_records by id, harmonizing demographics across multiple records (e.g., filling missing values, taking the minimum age), and applying manual corrections for known discrepancies.  
  6. Saves both the all\_records and single\_subj\_records dataframes as CSV files.


