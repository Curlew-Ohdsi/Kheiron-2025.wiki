# Unorganized Notes on Strategus 
This is a page to keep notes as we're working on understanding Strategus. This is an informal page intended to be a scratch pad to get down on (virtual) paper important information as it reveals itself.  

## Strategus Web Pages

Github repository (includes rendered README.md):<br/>
https://github.com/OHDSI/Strategus 

Main documentation page (introduction):<br/>
https://ohdsi.github.io/Strategus/<br/>
This page is mostly installation instructions and links to pdf versions of the documentation.  <br/>
This page also includes the following:

### Using Strategus
The high-level steps in using Strategus consists of the following:

Create the analysis specification for the study. This will include things like picking the cohorts for the study and to specify the analysis settings for each the HADES modules (i.e. Cohort Diagnostics, Comparative Cohort Study, etc). See the [Creating Analysis Specification](https://ohdsi.github.io/Strategus/articles/CreatingAnalysisSpecification.html) article for more details.
Create the execution settings that specify how to connect to the OMOP CDM in your environment and execute your study. See the [Execute Strategus](https://ohdsi.github.io/Strategus/articles/ExecuteStrategus.html) for more details.
Upload the results and use Shiny to view the results. See the [Working with Results](https://ohdsi.github.io/Strategus/articles/WorkingWithResults.html) for more details.

