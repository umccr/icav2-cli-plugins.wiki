Welcome to the ICAv2 CLI Plugins Home Page

## Installation

Please head to the [installation page][installation_page] for instructions on how to install this plugin.

## Legend

* No emoji:  Delivered
* :bullettrain_front:  Next release
* :taxi:  Coming soon 
* :briefcase:  In progress

## Context Handling

For information on icav2 context handling, please visit the [context page][context_page].

This includes:

* icav2 projects enter :bullettrain_front: 
  * For switching project contexts within a single terminal

## Project Data

For information on plugins for icav2 projectdata, please visit the [projectdata page][projectdata_page] 

This includes:
* icav2 projectdata ls  :bullettrain_front:
  * For quick non-recursive listing of files / folders in a directory
* icav2 projectdata view  :bullettrain_front:
  * For quick viewing of a file in a project context without needing to first download the file
* icav2 projectdata s3-sync-download  :bullettrain_front:
  * For downloading a directory through aws s3 sync
* icav2 projectdata s3-sync-upload  :bullettrain_front:
  * For uploading a directory through aws s3 sync
* icav2 projectdata create-download-script  :taxi:


## Project Pipelines

For information on plugins for icav2 projectpipelines, please visit the [projectpipeline_page][projectpipeline_page]

This includes:
* icav2 projectpipeline create-cwl-workflow-from-zip  :bullettrain_front:
  * Given a zip file, create a cwl workflow in the current project context
* icav2 projectpipeline create-cwl-wes-input-template  :bullettrain_front:
  * Create a CWL WES input template for a given pipeline id or pipeline code
* icav2 projectpipeline start-cwl-wes  :bullettrain_front:
  * Start a pipeline analysis from an input template

## Project Analyses

For information on plugins for icav2 projectanalysis, please visit the [projectanalysis_page][projectanalysis_page]

This includes:
* icav2 projectanalysis get-cwl-analysis-input-json  :bullettrain_front:
  * Get the input json given an analysis id
* icav2 projectpipeline get-cwl-analysis-output-json  :bullettrain_front:
  * Get the output json given an analysis id
* icav2 projectpipeline list-analysis-steps  :bullettrain_front:
  * List the analysis steps for a running, complete or failed pipeline analysis
* icav2 projectpipeline get-analysis-step-logs  :bullettrain_front:
  * Get the stdout or stderr given an analysis id and analysis step

[installation_page]: Installation
[context_page]: commands/ContextHandling
[projectdata_page]: commands/ProjectData
[projectanalysis_page]: commands/ProjectAnalyses