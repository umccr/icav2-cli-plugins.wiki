- [Main usage](#main-usage)
- [Create CWL Pipeline from ZIP](#create-cwl-pipeline-from-zip)
  - [Help](#help)
  - [Autocompletion](#autocompletion)
- [Create CWL Pipeline from GitHub Release](#create-cwl-pipeline-from-github-release)
  - [Help](#help-1)
  - [Autocompletion](#autocompletion-1)
- [Create WES Input Template](#create-wes-input-template)
  - [Autocompletion](#autocompletion-2)
  - [Example](#example)
- [Start WES](#start-wes)
  - [Example](#example-1)
  - [Autocompletion](#autocompletion-3)
- [Release](#release)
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
  create-cwl-pipeline-from-zip             Upload a CWL Workflow to ICAv2 from a local zip path
  create-cwl-pipeline-from-github-release  Upload a CWL Workflow to ICAv2 from a GitHub Release
  create-nextflow-pipeline-from-nf-core    Upload a nf-core pipeline to ICAv2
  create-nextflow-pipeline-from-zip        Upload a nextflow pipeline from a zip file
  create-wes-input-template                Create a template for an ICAv2 pipeline
  start-wes                                Launch an ICAv2 Pipeline from a WES yaml
  update                                   Update a projectpipeline
  download                                 Download a projectpipeline to a zip file
  release                                  Release a projectpipeline

Flags:
  -h, --help   help for projectpipelines

Global Flags:
  -t, --access-token string    JWT used to call rest service
  -o, --output-format string   output format (default "table")
  -s, --server-url string      server url to direct commands
  -k, --x-api-key string       api key used to call rest service

Use "icav2 projectpipelines [command] --help" for more information about a command.

```

## Create CWL Pipeline from ZIP

Deploy a CWL workflow to a project in ICAv2 from a zip file

### Help

```text
Usage:
    icav2 projectpipelines create-cwl-pipeline-from-zip help
    icav2 projectpipelines create-cwl-pipeline-from-zip <zipped_workflow_path>
                                                        [--analysis-storage=<analysis_storage_id_or_size>]
                                                        [--json]

Description:
    From a zip file, deploy a workflow to icav2

Options:
    <zipped_workflow_path>                             Required, path to zipped up workflow
    --analysis-storage=<analysis_storage_id_or_size>   Optional, the analysis storage id or size [default: Small]

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectpipelines create-cwl-pipeline-from-zip tabix_workflow.zip --analysis-storage Small
```

### Autocompletion

Use the `<tab>` command to list available analysis storage sizes

## Create CWL Pipeline from GitHub Release

Deploy a workflow to a project in ICAv2 by specifying a GitHub release

### Help

```text
Usage:
    icav2 projectpipelines create-cwl-pipeline-from-github-release help
    icav2 projectpipelines create-cwl-pipeline-from-github-release <github_release_url>
                                                                   [--analysis-storage=<analysis_storage_id_or_size>]
                                                                   [--json]

Description:
    From a GitHub release, deploy a workflow to ICAv2

Options:
    <github_release_url>                               Required, path to GitHub release url
    --analysis-storage=<analysis_storage_id_or_size>   Optional, analysis storage id or size [default: Small]
    --json                                             Optional, write pipeline id and code to stdout in json format

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Requirements:
    Requires 'gh' binary to be installed

Example:
    icav2 projectpipelines create-cwl-pipeline-from-github-release https://github.com/umccr/cwl-ica/releases/tag/dragen-pon-qc/3.9.3__221221152834 --analysis-storage Small
```

### Autocompletion

Use the `<tab>` command to list available analysis storage sizes

## Create WES Input Template

Given a pipeline ID or pipeline code, create a WES input template ready for launch.

```text
Usage:
    icav2 projectpipelines create-wes-input-template help
    icav2 projectpipelines create-wes-input-template (--pipeline=<pipeline_id_or_code>)
                                                     (--user-reference=<user_reference>)
                                                     [--analysis-output=<analysis_output_uri_or_path>]
                                                     [--ica-logs=<ica_logs_uri_or_path>]
                                                     [--cache=<cache_uri_or_path>]
                                                     [--analysis-storage=<analysis_storage_id_or_size>]
                                                     [--activation-id=<activation_id>]
                                                     [--user-tag=<user_tag>]...
                                                     [--technical-tag=<technical_tag>]...
                                                     [--reference-tag=<reference_tag>]...
                                                     [--idempotency-key=<idempotency_key>]
                                                     [--output-template-yaml-path=<output_template_yaml_path>]

Description:
    Create a WES input template for a CWL or Nextflow pipeline ready for launching on the ICAv2 platform.

Options:
    --pipeline=<pipeline_id_or_code>                         Required, id (or code) of the pipeline you wish to launch
    --user-reference=<user_reference>                        Required, name of the workflow analysis

    --analysis-output=<analysis_output_uri_or_path>          Optional, the uri or project path to where the final directory out/ is placed.
                                                             Must be specified either here or when launched with start-wes
    --ica-logs=<ica_logs_uri_or_path>                        Optional, the uri or project path to where the final directory ica_logs/ is placed.
                                                             Must be specified either here or when launched with start-wes
    --cache=<cache_uri_or_path>                              Optional, used by nextflow pipelines to upload the samplesheet input file

    --analysis-storage=<analysis_storage_id_or_size>         Optional, analysis storage id or size, overrides the default analysis storage size

    --activation-id=<activation_id>                          Optional, the activation id used by the pipeline analysis. This can also be inferred at runtime

    --user-tag=<user_tag>                                    User tags to attach to the analysis pipeline, specify multiple times for multiple user tags
    --technical-tag=<technical_tag>                          Technical tags to attach to the analysis pipeline, specify multiple times for multiple technical tags
    --reference-tag=<reference_tag>                          Reference tags to attach to the analysis pipeline, specify multiple times for multiple reference tags

    --idempotency-key=<idempotency_key>                      Optional, idempotency key for the analysis run

    --output-template-yaml-path=<output_template_yaml_path>  Optional, output template yaml path, parent directory must exist.
                                                             If not specified or set as '-' then output will be written to stdout

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectpipelines create-wes-input-template --user-reference tabix-analysis-test --pipeline tabix-workflow --output-template-yaml-path launch.wes.yaml --analysis-output /test_data/v2/tabix/
```

### Autocompletion

Use the `<tab>` command to get the pipeline id or pipeline code, OR analysis storage sizes.

### Example

Generate a launch template for the `tabix-workflow` pipeline:

```bash
icav2 projectpipelines create-wes-input-template \
  --user-reference tabix-analysis-test \
  --pipeline tabix-workflow \
  --analysis-output icav2://playground_v2/test_data/v2/tabix/out/ \
  --output-template-yaml-path tabix.wes.yaml
```

This writes a `tabix.wes.yaml` template that you fill in before launching with `start-wes`:

```yaml
# Name of analysis
user_reference: tabix-analysis-test
# Inputs JSON body
inputs:
  vcf_file:
    class: File
    location: icav2://playground_v2/path/to/input.vcf.gz
# Engine parameters
engine_parameters:
  pipeline: tabix-workflow
  analysis_output: icav2://playground_v2/test_data/v2/tabix/out/
  analysis_storage: Small
```

## Start WES

Launch a pipeline analysis from a WES launch template.

```text
Usage:
    icav2 projectpipelines start-wes help
    icav2 projectpipelines start-wes (--launch-yaml=<launch_yaml>)
                                     [--user-reference=<user_reference>]
                                     [--pipeline=<pipeline_id_or_code>]
                                     [--analysis-output=<analysis_output_uri_or_path>]
                                     [--ica-logs=<ica_logs_uri_or_path>]
                                     [--cache=<cache_uri_or_path>]
                                     [--analysis-storage=<analysis_storage_id_or_size>]
                                     [--activation-id=<activation_id>]
                                     [--user-tag=<user_tag>]...
                                     [--reference-tag=<reference_tag>]...
                                     [--technical-tag=<technical_tag>]...
                                     [--idempotency-key=<idempotency_key>]
                                     [--create-analysis-json-output-path=<output_path>]
                                     [--json]

Description:
    Launch an analysis on icav2.
    Please refer to 'icav2 projectpipelines create-wes-input-template' documentation for generating the launch yaml file.

    Your launch yaml must contain the following keys:
      * user_reference (the name of the pipeline analysis run - can also be specified on the cli)
      * inputs (the CWL or Nextflow input json dict)
      * engine_parameters:
        * pipeline ( Optional, pipeline id or code can also be specified on the cli)
        * analysis_output ( Optional, analysis output can also be specified on the cli)
        * cache ( Optional, only for Nextflow pipelines that use a samplesheet input)
        * user_tags / technical_tags / reference_tags (Optional)
        * analysis_storage (Optional, can also be specified on cli or will use pipeline default)
        * activation_id (Optional, can also be specified on cli or will be generated by this command)
        * cwltool_overrides (Optional, used to override keys in the analysis)

    When specifying files or directories in your inputs key in the launch yaml, you can set the
    location attribute to the following URI syntax:
      * icav2://project_id/data_path or
      * icav2://project_name/data_path
    These will then be mounted into your analysis at runtime.

Options:
    --launch-yaml=<launch_yaml>                              Required, launch yaml generated by create-wes-input-template

    --user-reference=<user_reference>                        Optional, user reference for the analysis
                                                             Must be specified on the CLI or in the launch yaml

    --pipeline=<pipeline_id_or_code>                         Optional, pipeline id or code of the pipeline you wish to launch
                                                             Must be specified on the CLI or in the launch yaml

    --analysis-output=<analysis_output_uri_or_path>          Optional, the uri or path to where the analysis directory out/ is placed
    --ica-logs=<ica_logs_uri_or_path>                        Optional, the uri to where the directory ica_logs/ is placed
    --cache=<cache_uri_or_path>                              Optional, the uri or path to where the analysis cache is placed

    --analysis-storage=<analysis_storage_id_or_size>         Optional, analysis storage id or size, overrides the default analysis storage size

    --activation-id=<activation_id>                          Optional, the activation id used by the pipeline analysis

    --user-tag=<user_tag>                                    Optional, user tags to attach to this analysis, can be specified multiple times
    --technical-tag=<technical_tag>                          Optional, technical tags to attach to this analysis, can be specified multiple times
    --reference-tag=<reference_tag>                          Optional, reference tags to attach to this analysis, can be specified multiple times

    --idempotency-key=<idempotency_key>                      Optional, idempotency key for the analysis run

    --create-analysis-json-output-path=<output_path>         Optional, path to output a json file that contains the body for a create analysis
                                                             Useful for reproducibility and debugging
    --json                                                   Optional, write json to stdout, useful for debugging

Environment:
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, taken from ~/.session.ica.yaml otherwise)

Example:
    icav2 projectpipelines start-wes --launch-yaml /path/to/input.yaml
```

### Example

Launch an analysis from a completed template and capture the analysis id:

```bash
analysis_id="$( \
  icav2 projectpipelines start-wes \
    --launch-yaml tabix.wes.yaml \
    --create-analysis-json-output-path launch_tabix_analysis.json \
    --json | \
  jq --raw-output '.analysis_id' \
)"
```

```text
2023-03-15 09:15:14 - INFO - launch_workflow - Dereferencing input json and collecting mount paths
2023-03-15 09:15:29 - INFO - launch_workflow - Creating analysis object
2023-03-15 09:15:35 - INFO - launch_workflow - Successfully launched analysis with analysis id 'fc79803f-9ae4-4a04-ade7-d8d6bbb54aee' and user reference 'tabix-analysis-test'
```

### Autocompletion

Use the `<tab>` command to get the pipeline id or pipeline code

## Release

Release a project pipeline

```text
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

### Autocompletion

N/A
