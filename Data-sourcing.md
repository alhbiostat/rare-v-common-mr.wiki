
Data used in this project have been sourced as follows:

## DeepRVAT gene impairment scores
*Study: "Integration of variant annotations using deep set networks boosts rare variant association testing" (Clarke, B. 2024, Nat. Gen.)*

**Data (`/data/sumstats/deeprvat`):**
- Gene-trait association summary statistics accessed here: https://zenodo.org/records/12736824
    - `UKBB_470k_deeprvat_results.csv`
    - Association testing results from DeepRVAT on the 470k UK Biobank WES dataset, covering all tested genes and traits. 
Tests were performed on the full dataset and on Caucasian individuals ("cohort" column). "Significant" indicates 
significance after multiple testing correction (FWER < 5%)*

**Handling:**
- Summary statistics were split into trait-specific files using `split_deeptvat_sumstats.sh`

**Auxiliary files:**
`deeprvat_phenotypes.txt` (list 34 quantitative and 63 binary traits)\
`deeprvat_ukbdatafields_continuous.txt` (lists UKB data fields for quantitiative traits)\
`deeprvat_binary.txt` (list search terms for binary traits)

**Study Supplement:**\
`resources/Clarke_etal/41588_2024_1919_MOESM4_ESM.xlsx` (Table S4 contains phenotype metadata) \
`resources/Jurgen_etal/NIHMS1766777-supplement-Supplementary_Tables.xlsx` (Table S1 contains info on curated disease phenotypes by Jurgens S. et al. also used in this study)
 
## Genebass single variant associations
* Study: "Systematic single-variant and gene-based association testing of thousands of phenotypes in 394,841 UK Biobank exomes" (Karczewski, K. 2022, Cell Genomics)*

### Data (`/data/sumstats/genebass`)

- Hail matrix tables for single variant and gene burden tests available here: https://app.genebass.org/downloads
    - results.mt
    - variant_results.mt
    - pheno_results.ht
These are stored on the P1 server: /local-scratch/data/hg38/genebass

"Genebass is a resource of exome-based association statistics, made available to the public. The dataset encompasses 4,529 phenotypes 
with gene-based and single-variant testing across 394,841 individuals with exome sequence data from the UK Biobank."

- Genebass phenotypes best matched with the DeepRVAT phenotypes above were pulled from the Genebass study metadata file
using pull_requiredfiles.sh with a combination of UKB phenocode matching and trait string grepping followed by and manually curation
based on Jurgen et. al. phenotype definitions in the supplement above:
    - genebass_wes_studymetadata.tsv (copied from  P1:/local-scratch/data/ukb-seq/downloads/genebass)
    - genebass_wes_requiredstudies.tsv (matching 87/97 DeepRVAT studies, see modified Table S4 for matched and missing traits)

- scripts/01_dataextraction/001_extractfromgenebass.py was used to extract gene and variant results from Genebass Hail matrix format tables
(currently just for the set of DeepRVAT overlapping exposures and outcomes that will be assessed by MR)
Run on the P1 server, studies saved to: /home/kf23130/Projects/022_RarevsCommonVariantMR/data/genebass
