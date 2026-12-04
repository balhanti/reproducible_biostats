# Resources for Reproducible Research in Collaborative Academic Health Center Biostatistics Units

Supplementary material for the paper "Implementing Reproducible Research in Collaborative Academic Health Center Biostatistics Units"

> **Status:** This repository accompanies a manuscript submitted to *Academic Medicine* (2026). Citation information will be added upon publication.

The following resources provide examples of artifacts supporting reproducible research for biostatistics units in academic health centers. They are organized by the eight implementation stages described in the paper. Section numbers correspond to the eight implementation stages in Supplementary Material 1.

This is intended to be a "Living Supplement", allowing for updates as new resources are made available, and correcting for any URL changes to ensure accuracy and relevance.

**Suggest a resource:** Readers are invited to suggest additional resources by [opening an issue](https://github.com/balhanti/reproducible_biostats/issues).

The version of the list that was published at the time of the article can be found [here](https://github.com/balhanti/reproducible_biostats/releases/tag/v1.0). The most recent version can be found [here](https://github.com/balhanti/reproducible_biostats).

A list of contributors to this repository can be found in [CONTRIBUTORS.md](CONTRIBUTORS.md).

This repository and all files contained within it are under the [CC-BY-4.0 license](https://creativecommons.org/licenses/by/4.0/). External links are under the respective copyright and licenses as stated on the external sites.

## Contents

1. [Stage 1: Needs Assessment](#stage-1-needs-assessment)
2. [Stage 2: Folder Structure (Study Setup)](#stage-2-folder-structure-study-setup)
3. [Stage 3: Project-Level Documentation](#stage-3-project-level-documentation)
4. [Stage 4: Data and Code Documentation](#stage-4-data-and-code-documentation)
5. [Stage 5: Version Control](#stage-5-version-control)
   1. [Version Control Systems](#version-control-systems)
   2. [Repository Examples and Guidance](#repository-examples-and-guidance)
6. [Stage 6: Environment Control](#stage-6-environment-control)
   1. [R Dependency Management](#r-dependency-management)
   2. [Literate Programming](#literate-programming)
   3. [Containers](#containers)
7. [Stage 7: Dissemination](#stage-7-dissemination)
8. [Stage 8: Evaluation](#stage-8-evaluation)
9. [R Packages for Reproducibility](#r-packages-for-reproducibility)

## Stage 1: Needs Assessment

| Resource | Description |
|----------|-------------|
| [QuanTS Reproducibility Checklist (PDF)](files/checklists/QuanTS%20Reproducibility%20Checklist.pdf) | Project checklist for reproducible quantitative projects, created by the [Quantitative Team Science (QuanTS) Program](https://www.quantsprogram.com/). It can be used to assess a unit's current practices and identify gaps before implementation. |
| [Reporting and documentation guidelines for reproducible statistics in research (Link)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11376350/table/T1/) | Checklist for reproducibility considerations in collaborative statistics projects, from [Hochheimer et al. 2024](https://doi.org/10.1002/sta4.653) |

## Stage 2: Folder Structure (Study Setup)

| Resource | Description |
|----------|-------------|
| [Reproducible Research Git Repository Template (Link)](https://github.com/chochheimer/Reproducibility_Leadership) | A template and example repository demonstrating folder structure and documentation practices. This is described in [Hochheimer et al., 2024 "Reproducible research practices: A tool for effective and efficient leadership in collaborative statistics"](https://doi.org/10.1002/sta4.653) |
| [Northwestern University Biostatistics Collaboration Center (BCC) file structure and project organization (PDF)](files/file-structure/NU%20BCC%20File%20Structure%20and%20Project%20Organization.pdf) | Provides instructions for members of the [Northwestern University Biostatistics Collaboration Center (BCC)](https://www.feinberg.northwestern.edu/sites/bcc/index.html) on the location of projects, the naming convention for project folders, and the sub-folders and contents within each project folder. It also provides instructions on documentation practices, such as a README or SAP, and commenting of source code. |
| [OpenSourceRepoTemplate](https://github.com/CodeFactoryBerlin/OpenSourceRepoTemplate) | Template GitHub project, as described in [this Medium article](https://medium.com/code-factory-berlin/github-repository-structure-best-practices-248e6effc405). While geared towards open source software projects, a similar folder structure could be adapted for statistical analysis projects. |
| [Writing READMEs for Research Data (Cornell University Data Services) (Link)](https://data.research.cornell.edu/data-management/sharing/readme/) | Downloadable template and instructions with recommended content for creating a research dataset README file. Also includes considerations such as if/when to include licenses or other restrictions. |

## Stage 3: Project-Level Documentation

| Resource | Description |
|----------|-------------|
| [Scope of Work (SOW) guidelines - Peterson et al. 2022 (Link)](https://doi.org/10.1002/sta4.496) | Published guidelines and strategies for writing scopes of work for statistical consulting. |
| [CBHDS Statistical Analysis Plan Template (Word)](files/saps/CBHDS%20Statistical%20Analysis%20Plan%20Template.docx) | SAP template used by the [Center for Biostatistics and Health Data Science (CBHDS)](https://biostat.centers.vt.edu/) at Virginia Tech. |
| [Duke CTSI Statistical Analysis Plan Template (Word)](files/saps/DukeCTSI-SAP%20template.docx) | SAP template used by Duke Clinical & Translational Science Institute's [Biostatistics, Epidemiology, and Research Design (BERD) Core](https://ctsi.duke.edu/research-support/berd). |
| [Duke BERD Methods Core Resources (Link)](https://biostat.duke.edu/research/berd-methods-core/resources) | Resources page from the Duke BERD Methods Core, including the SAP template listed above. |
| [Planning for Change Guide, Northwestern University (Link)](https://prism.northwestern.edu/records/tfq45-jbq34) | A guide for anticipating and documenting changes to a study. |
| [Planning for Change Worksheet, Northwestern University (Link)](https://prism.northwestern.edu/records/8w7dg-bq480) | Companion worksheet to the Planning for Change guide. |

### Components of a Statistical Analysis Plan (SAP)

This table corresponds to Table S1 of the supplement.

| Section | Component | Considerations for reproducible research |
|---------|-----------|------------------------------------------|
| Administrative information | SAP version with dates | Provides a unique reference for the SAP, which can be included in other documentation or source code comments. |
|  | SAP revision history with dates | Transparency of any decisions made regarding the analysis plan. Should include not only what change was made but capture the rationale of why the change was made. |
|  | Names and roles of SAP contributors | Allows for follow-up contact if there are questions when reproducing the work. |
| Introduction & study population | Formulating the research question with clear details including time windows | |
|  | Clear definition of the study population and eligibility criteria | |
|  | Clear definitions of primary, secondary, and exploratory outcomes | |
|  | Sampling approach that was used | |
| Data information | Specifications for pulling data from existing data sources (e.g., EHR, claims) where applicable | Described in a way that ensures subsequent data pulls or refreshes can be repeated in the same way. |
|  | Location and name(s) of the analytic dataset file(s) and GitHub repositories where applicable | Provides pointers to the exact location where data files are stored. Should also describe other naming conventions used to disambiguate which version of a dataset should be used (if multiple exist). |
|  | Definitions and/or specifications for derived variables including variable names | |
| Analysis | Level of statistical significance | |
|  | How multiplicity will be handled | |
|  | What analysis methods will be used for each outcome | |
|  | How confounding will be addressed | |
|  | How assumptions will be checked | |
|  | Clear subgroup and sensitivity analyses specified | |
|  | Handling of missing data | |
| References | Referencing literature that statistical methods are based on | |
|  | References for software used | Reproducibility at the level of specific versions of software, including packages/dependencies. |

*Abbreviations: SAP, Statistical Analysis Plan; EHR, Electronic Health Record.*

## Stage 4: Data and Code Documentation

See also [R Packages for Reproducibility](#r-packages-for-reproducibility) (e.g., `datadictionary`, `styler`).

| Resource | Description |
|----------|-------------|
| [Data Dictionaries (Harvard Medical School) (Link)](https://datamanagement.hms.harvard.edu/collect-analyze/documentation-metadata/data-dictionary) | Geared more towards individual datasets, this site provides an introduction to creating data dictionaries, with links to additional references and resources. |
| [Data Dictionaries (USGS) (Link)](https://www.usgs.gov/data-management/data-dictionaries) | Geared more towards large data products, this site provides an introduction to creating data dictionaries, with links to additional references and resources. |
| [Data Dictionary - Patterson et al. 2018 (Excel)](files/data-dictionary/Patterson%20et%20al%202018%20-%20Data%20Dictionary.xlsx) | Example of a manually created data dictionary from the paper: Patterson, F., Lozano, A., Huang, L., Perkett, M., Beeson, J., & Hanlon, A. (2018). Towards a demographic risk profile for sedentary behaviours in middle-aged British adults: a cross-sectional population study. BMJ open, 8(7), e019639. [https://doi.org/10.1136/bmjopen-2017-019639](https://doi.org/10.1136/bmjopen-2017-019639) |
| [Data Dictionary - Riegel et al. 2019 (Excel)](files/data-dictionary/Riegel%20et%20al%202019%20-%20Data%20Dictionary.xlsx) | Example of a data dictionary generated by SAS from the paper: Riegel, B., Daus, M., Lozano, A. J., Malone, S. K., Patterson, F., & Hanlon, A. L. (2019). Shift Workers Have Higher Blood Pressure Medicine Use, But Only When They Are Short Sleepers: A Longitudinal UK Biobank Study. Journal of the American Heart Association, 8(20), e013269. [https://doi.org/10.1161/JAHA.119.013269](https://doi.org/10.1161/JAHA.119.013269) |
| [Example Data Dictionary (Excel)](files/data-dictionary/Example_data_dictionary.xlsx) | Data dictionary created by R with additional manual specifications for a cohort of patients with demographics and vitals data between birth and 5 years old to study early markers of childhood obesity. |
| [CAHMI SAS Codebook (PDF)](files/data-dictionary/CAHMI%20DRC%202023%20NSCH%20SAS%20Codebook.pdf) | Provides both documentation and SAS program syntax used to create the dataset for the National Survey of Children's Health (NSCH).<br/><br/>Child and Adolescent Health Measurement Initiative (CAHMI) (2025). 2023 National Survey of Children's Health. SAS codebook for data users: Child and Family Health Measures, National Performance and Outcome Measures, and Subgroups, Version 1.0. Data Resource Center for Child and Adolescent Health supported by Cooperative Agreement U59MC27866 from the U.S. Department of Health and Human Services, Health Resources and Services Administration (HRSA), Maternal and Child Health Bureau (MCHB). Retrieved [2026-01-23] from [childhealthdata.org](https://www.childhealthdata.org/) |

## Stage 5: Version Control

### Version Control Systems

| Resource | Description |
|----------|-------------|
| [GitHub (Link)](https://github.com/) | Provides a web front-end for `git` version control. |
| [GitLab (Link)](https://gitlab.com/) | Provides a web front-end for `git` version control. |
| [Bitbucket (Link)](https://www.atlassian.com/software/bitbucket) | Provides a web front-end for `git` version control. |
| [`git` (Link)](https://git-scm.com/) | Open source version control system. |
| [Subversion (`svn`) (Link)](https://subversion.apache.org/) | Open source version control system. |

### Repository Examples and Guidance

| Resource | Description |
|----------|-------------|
| [GitHub repository structure best practices (Medium)](https://medium.com/code-factory-berlin/github-repository-structure-best-practices-248e6effc405) | An introductory article on organizing the folders, files, and README of a GitHub repository (written for open-source software). |
| [Microsoft Terminal repository (Link)](https://github.com/microsoft/terminal/tree/main) | An actively maintained open-source repository. |
| [Reproducible Research Git Repository Template (Link)](https://github.com/chochheimer/Reproducibility_Leadership) | An example research repository with README files and examples of the "3 C's" (comprehensive, collaborator, circulation) framework. |

## Stage 6: Environment Control

### R Dependency Management

| Resource | Description |
|----------|-------------|
| [renv (Link)](https://rstudio.github.io/renv/) | A dependency management toolkit for R that makes it easier to support project-specific dependencies. |
| [packrat (Link)](https://cran.r-project.org/web/packages/packrat/index.html) | A dependency management system for projects and their R package dependencies. Allows you to manage the R packages your project depends on in an isolated, portable, and reproducible way. |

### Literate Programming

| Resource | Description |
|----------|-------------|
| [R Markdown (Link)](https://rmarkdown.rstudio.com/) | Allows weaving together document text alongside code - primarily R, but other languages supported - to generate reproducible documents. |
| [Quarto (Link)](https://quarto.org/) | An open-source scientific and technical publishing environment, allowing you to weave together code and documentation in a reproducible manner. |
| [Jupyter (Link)](https://jupyter.org/) | Electronic notebook environment that allows you to combine analytic code across multiple languages with documentation and analyses. |
| [StatTag (Link)](https://sites.northwestern.edu/stattag/) | Supports reproducible research within Microsoft Word documents, allowing you to connect R, SAS, Stata, and Python code to your manuscript or report. |

### Containers

| Resource | Description |
|----------|-------------|
| [Docker (Link)](https://www.docker.com/) | Allows packaging an entire computational environment to ensure reproducible execution of code. |
| [Podman (Link)](https://podman.io/) | Free and open-source solution that allows packaging an entire computational environment to ensure reproducible execution of code. |
| [Apptainer (formerly Singularity) (Link)](https://apptainer.org/) | Secure, portable, and easy-to-use container system that supports packaging an entire computational environment for reproducible execution. |

## Stage 7: Dissemination

| Resource | Description |
|----------|-------------|
| [The 3 C's Framework - eCOTS 2022 session (Link)](https://www.causeweb.org/cause/ecots/ecots22/program/breakout/11) | Conference session describing the 3 C's (comprehensive, collaborator, circulation) framework for sharing reproducible work. |
| [Mehta and Moore 2022, *Journal of Statistics and Data Science Education* (Link)](https://doi.org/10.1080/26939169.2022.2118644) | Publication on the 3 C's framework. |

## Stage 8: Evaluation

The following metrics and activities can be used to evaluate reproducibility systems after they are put in place. Evaluation tools can be added to this section as they become available.

1. [QuanTS Reproducibility Checklist](files/checklists/QuanTS%20Reproducibility%20Checklist.pdf)
2. Reproducibility audit
3. Regular peer/mentor reviews of folders and code
4. SAP/SOW completeness checks (using SOPs as rubric)
5. README completeness audits across project folders
6. Version and/or environment control rate (e.g., what proportion of projects use Git?)
7. Track time for a new biostatistician to become productive on an inherited project before and after implementation of new systems
8. Proportion of projects with pre-registered SAPs
9. Internal re-execution audit
10. Track hours logged at the revision stage: does the team spend less time when reproducible practices were used?
11. Staff self-assessment on familiarity with and use of reproducible tools and practices

## R Packages for Reproducibility

These packages support several stages (primarily Stages 2, 4, and 6). This table corresponds to Table S2 of the supplement, with `packrat` added.

| Resource | Description |
|----------|-------------|
| [CIDAtools (Link)](https://github.com/CIDA-CSPH/CIDAtools) | Organization-specific example of an R package to implement folder structure and READMEs for each one |
| [datadictionary (Link)](https://cran.r-project.org/package=datadictionary) | Creates a data dictionary from any dataframe or tibble in your R environment. |
| [renv (Link)](https://rstudio.github.io/renv/) | Records exact package versions per project. |
| [packrat (Link)](https://cran.r-project.org/web/packages/packrat/index.html) | A dependency management system for projects and their R package dependencies. |
| [targets (Link)](https://docs.ropensci.org/targets/) | Dependency tracking across scripts. |
| [sessioninfo (Link)](https://cran.r-project.org/package=sessioninfo) | Outputs package versions, source, and operating system. |
| [styler (Link)](https://styler.r-lib.org/) | Enforces a shared style to make code more readable. |
| [rmarkdown (Link)](https://rmarkdown.rstudio.com/) | Literate reporting. |
| [quarto (Link)](https://quarto.org/) | Literate reporting. |
