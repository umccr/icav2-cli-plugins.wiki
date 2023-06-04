- [Main usage](#main-usage)
- [Create CWL Workflow from ZIP](#create-cwl-workflow-from-zip)
  - [Help](#help)
  - [Autocompletion](#autocompletion)
- [Create CWL Workflow from GitHub Release](#create-cwl-workflow-from-github-release)
  - [Help](#help-1)
  - [Autocompletion](#autocompletion-1)
  - [GIF Example](#gif-example)
- [Create CWL WES Input Template](#create-cwl-wes-input-template)
  - [Autocompletion](#autocompletion-2)
  - [GIF Example](#gif-example-1)
- [Start CWL WES](#start-cwl-wes)
  - [GIF Example](#gif-example-2)
  - [Autocompletion](#autocompletion-3)
- [Release](#release)
  - [GIF Example](#gif-example-3)
  - [Autocompletion](#autocompletion-4)

## Main usage

```

Usage:
  icav2 projectpipelines <command> <args...>

Available Commands:
  create      Create a pipeline
  input       Retrieve input parameters of pipeline
  link        Link pipeline to a project
  list        List of pipelines for a project
  start       Start a pipeline
  unlink      Unlink pipeline from a project

Plugin Commands:
  create-cwl-workflow-from-zip             Upload a CWL Workflow to ICAv2 from a local zip path
  create-cwl-workflow-from-github-release  Upload a CWL Workflow to ICAv2 from a GitHub Release
  create-cwl-wes-input-template            Create a template for a CWL pipeline
  start-cwl-wes                            Launch a CWL workflow from a WES yaml

Flags:
  -h, --help   help for projectpipelines

Global Flags:
  -t, --access-token string    JWT used to call rest service
  -o, --output-format string   output format (default "table")
  -s, --server-url string      server url to direct commands
  -k, --x-api-key string       api key used to call rest service

Use "icav2 projectpipelines [command] --help" for more information about a command.

```

## Create CWL Workflow from ZIP

Deploy a CWL workflow to project in ICAV2 from a zip file

### Help

```text
Usage:
    icav2 projectpipelines create-cwl-workflow-from-zip help
    icav2 projectpipelines create-cwl-workflow-from-zip <zipped_workflow_path>
                                                        [--analysis-storage-id=<analysis_storage_id> | --analysis-storage-size=<analysis_storage_size>]


Description:
    From a zip file, deploy a workflow to icav2

Options:
    <zipped_workflow_path>                             Required, path to zipped up workflow
    --analysis-storage-id=<analysis_storage_id>        Optional, takes precedence over analysis-storage-size
    --analysis-storage-size=<analysis_storage_size>    Optional, default is set to Small

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectpipelines create-cwl-workflow-from-zip tabix_workflow.zip --analysis-storage-size Small
```

### Autocompletion

Use the `<tab>` command to list available analysis storage sizes 

## Create CWL Workflow from GitHub Release

Deploy a workflow to project in ICAV2 by specifying a github release

### Help

```text
Usage:
    icav2 projectpipelines create-cwl-workflow-from-github-release help
    icav2 projectpipelines create-cwl-workflow-from-github-release <github_release_url>
                                                                   [--analysis-storage-id=<analysis_storage_id> | --analysis-storage-size=<analysis_storage_size>]

Description:
    From a GitHub release, deploy a workflow to ICAv2

Options:
    <github_release_url>                               Required, path to GitHub release url
    --analysis-storage-id=<analysis_storage_id>        Optional, takes precedence over analysis-storage-size
    --analysis-storage-size=<analysis_storage_size>    Optional, default is set to Small

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Requirements:
    Requires 'gh' binary to be installed

Example:
    icav2 projectpipelines create-cwl-workflow-from-github-release https://github.com/umccr/cwl-ica/releases/tag/dragen-pon-qc/3.9.3__221221152834 --analysis-storage-size Small
```

### Autocompletion

Use the `<tab>` command to list available analysis storage sizes 

### GIF Example

:construction:

## Create CWL WES Input Template

Given a pipeline ID or pipeline code, create an input template ready for launch.

```text
Usage:
    icav2 projectpipelines create-cwl-wes-input-template help
    icav2 projectpipelines create-cwl-wes-input-template (--pipeline-code=<pipeline_code> | --pipeline-id=<pipeline_id>)
                                                         (--user-reference=<user_reference> | --name=<name>)
                                                         (--output-template-yaml-path=<output_template_yaml_path>)
                                                         [--output-parent-folder-path=<output_parent_folder_path> | --output-parent-folder-id=<output_parent_folder_id>]
                                                         [--analysis-storage-size=<analysis_storage_size> | --analysis-storage-id=<analysis_storage_id>]
                                                         [--activation_id=<activation_id>]
                                                         [--user-tag=<user_tag>]...
                                                         [--technical-tag=<technical_tag>]...
                                                         [--reference-tag=<reference_tag>]...


Description:
    Create a WES input template for a CWL workflow ready for launch

Options:
    --pipeline-id=<pipeline_id>                              Optional, id of the pipeline you wish to launch
    --pipeline-code=<pipeline_code>                          Optional, name of the pipeline you wish to launch
                                                             Must specify at least one of --pipeline-code and --pipeline-id,
                                                             If both --pipeline-id and --pipeline-code are specified,
                                                             then --pipeline-id takes precedence
    --user-reference=<user_reference>                        Optional, name of the workflow analysis
    --name=<name>                                            Optional, name of the workflow analysis
                                                             If both --user-reference and --name are specified,
                                                             then --user-reference takes precedence
    --output-template-yaml-path=<output_template_yaml_path>  Required, Output template yaml path, parent directory must exist

    --output-parent-folder-id=<output_parent_folder_id>      Optional, the id of the parent folder to write outputs to
    --output-parent-folder-path=<output_parent_folder_path>  Optional, the path to the parent folder to write outputs to (will be created if it doesn't exist)
                                                             If both --output-parent-folder-id AND --output-parent-folder-path are specified,
                                                             then --output-parent-folder-id will take precedence
                                                             If neither parameter is set, output_parent_folder_path will be blank in
                                                             the engineParameters section

    --analysis-storage-id=<analysis_storage_id>              Optional, analysis storage id, overrides default analysis storage size
    --analysis-storage-size=<analysis_storage_size>          Optional, analysis storage size, one of Small, Medium, Large
                                                             If both --analysis-storage-id AND --analysis-storage-size are set
                                                             then --analysis-storage-size will take precendence
                                                             If neither parameter is set, the default parameter will be retrieved
                                                             from the pipeline

    --activation-id=<activation_id>                          Optional, the activation id used by the pipeline analysis
                                                             This can also be inferred at runtime

    --user-tag=<user_tag>                                    User tags to attach to the analysis pipeline, specify multiple times for multiple user tags
    --technical-tag=<technical_tag>                          User tags to attach to the analysis pipeline, specify multiple times for multiple technical tags
    --reference-tag=<reference_tag>                          User tags to attach to the analysis pipeline, specify multiple times for multiple reference tags

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectpipelines create-cwl-wes-input-template --user-reference tabix-analysis-test --pipeline-code tabix-workflow --output-template-yaml-path launch.wes.yaml --output-parent-folder-path /test_data/v2/tabix/

```

### Autocompletion

Use the `<tab>` command to get the pipeline id or pipeline code, OR analysis storage sizes.


### GIF Example

![gif_example](gifs/create_cwl_wes_input_template.gif)

## Start CWL WES

Start a pipeline given a path to an input CWL WES template

```text
Usage:
    icav2 projectpipelines start-cwl-wes help
    icav2 projectpipelines start-cwl-wes (--launch-yaml=<launch_yaml>)
                                         (--pipeline-code=<pipeline_code> | --pipeline-id=<pipeline_id>)
                                         [--output-parent-folder-path=<output_parent_folder_path> | --output-parent-folder-id=<output_parent_folder_id>]
                                         [--analysis-storage-size=<analysis_storage_size> | --analysis-storage-id=<analysis_storage_id>]
                                         [--activation-id=<activation_id>]
                                         [--create-cwl-analysis-json-output-path=<output_path>]

Description:
    Launch an analysis on icav2.
    Please refer to 'icav2 projectpipelines create-wes-input-template' documentation for generating the launch yaml file

    Your launch yaml should contain the following keys:
      * name | user_reference | userReference  (the name of the pipeline analysis run)
      * input | inputs (the CWL input json dict)
      * engine_parameters | engineParameters:
        * Which comprises the following keys:
          * output_parent_folder_id | outputParentFolderId (Optional, can also be specified on cli)
          * output_parent_folder_path | outputParentFolderPath (Optional, can also be specified on cli, will be created if it doesn't exist)
          * tags (Optional, a dictionary of lists with the following keys)
            * technical_tags | technicalTags  (Optional array of technical tags to attach to this pipeline analysis)
            * user_tags | userTags (Optional array of user tags to attach to this pipeline analysis)
            * reference_tags | referenceTags (Optional array of reference tags to attach to this pipeline analysis)
          * analysis_storage_id | analysisStorageId (Optional, can also be specified on cli or inferred by cwl-ica)
          * analysis_storage_size | analysisStorageSize (Optional, can also be specified on cli or inferred by cwl-ica)
          * activation_id | activationId (Optional, can also be specified on cli or inferred by cwl-ica)
          * cwltool_overrides | cwltoolOverrides (Optional, can also be specified in input as "cwltool:overrides")
          * stream_all_files | streamAllFiles (Optional, convert all files in the inputs to presigned url)  :construction:
          * stream_all_directories | streamAllDirectories (Optional, convert all directories in the inputs to presigned urls) :construction:

    When specifying files or directories in your launch yaml, you can set the location attribute to the following URI syntax:
      * icav2://project_id/data_path or
      * icav2://project_name/data_path
    These will then be mounted into your analysis at runtime.

Options:
    --launch-yaml=<launch_yaml>                              Required, input json similar to v1

    --pipeline-id=<pipeline_id>                              Optional, id of the pipeline you wish to launch
    --pipeline-code=<pipeline_code>                          Optional, name of the pipeline you wish to launch
                                                             Must specify at least one of --pipeline-id or --pipeline-code
                                                             If both --pipeline-id and --pipeline-code are specified,
                                                             then --pipeline-id takes precedence

    --output-parent-folder-id=<output_parent_folder_id>      Optional, the id of the parent folder to write outputs to
    --output-parent-folder-path=<output_parent_folder_path>  Optional, the path to the parent folder to write outputs to (will be created if it doesn't exist)
                                                             Cannot specify both --output-parent-folder-id AND --output-parent-folder-path

    --analysis-storage-id=<analysis_storage_id>              Optional, analysis storage id, overrides default analysis storage size
    --analysis-storage-size=<analysis_storage_size>          Optional, analysis storage size, one of Small, Medium, Large
                                                             If both --analysis-storage-id AND --analysis-storage-size are specified,
                                                             then --analysis-storage-id takes precedence

    --activation-id=<activation_id>                          Optional, the activation id used by the pipeline analysis

    --create-cwl-analysis-json-output-path=<output_path>     Optional, Path to output a json file that contains the body for a create cwl analysis (https://ica.illumina.com/ica/api/swagger/index.html#/Project%20Analysis/createCwlAnalysis)
                                                             Useful for reproducibility and debugging

Environment:
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, taken from ~/.session.ica.yaml otherwise)

Example:
    icav2 projectpipelines start-cwl-wes --launch-yaml /path/to/input.yaml --pipeline-code bclconvert_with_qc_pipeline__4_0_3
```

### GIF Example

![createcwlworkflowgif](gifs/start_cwl_wes.gif)

### Autocompletion

Use the `<tab>` command to get the pipeline id or pipeline code


## Release

Release a project pipeline

```
Usage:
    icav2 projectpipelines release help
    icav2 projectpipelines release <pipeline_id>


Description:
    Release a pipeline (changes pipeline status from draft to release)

Options:
    <pipeline_id>           Required, the id of the pipeline to be released

Environment:
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, taken from ~/.session.ica.yaml otherwise)

Example:
    icav2 projectpipelines release 6ec0a125-4e80-44f4-8312-0976a8bcd5d5
```

### GIF Example

:construction:

### Autocompletion

N/A