- [Main help](#main-help)
- [Get CWL Analysis Input JSON](#get-cwl-analysis-input-json)
  - [Help](#help)
  - [Autocompletion](#autocompletion)
  - [GIF Example](#gif-example)
- [Get CWL Analysis Output JSON](#get-cwl-analysis-output-json)
  - [Autocompletion](#autocompletion-1)
  - [GIF Example](#gif-example-1)
- [List Analysis Steps](#list-analysis-steps)
  - [Example](#example)
  - [Autocompletion](#autocompletion-2)
- [Get Analysis Step Logs](#get-analysis-step-logs)
  - [Example](#example-1)
  - [Autocompletion](#autocompletion-3)
- [Gantt Plot](#gantt-plot)
  - [Example](#example)
  - [Autocompletion](#autocompletion-4)

## Main help

```
Usage:
  icav2 projectanalyses <command> <args...>

CLI Commands:
  get         Get the details of an analysis
  input       Retrieve input of analyses commands
  list        List of analyses for a project
  output      Retrieve output of analyses commands
  update      Update tags of analyses

Plugin Commands:
  get-cwl-analysis-input-json      Get input json for cwl analysis
  get-cwl-analysis-output-json     Get output json for cwl analysis
  list-analysis-steps              List the steps for a cwl analysis
  get-analysis-step-logs           Get the log outputs for a cwl analysis step
  gantt-plot                       Create a gantt-plot for analysis

Flags:
  -h, --help   help for projectanalyses

Global Flags:
  -t, --access-token string    JWT used to call rest service
  -o, --output-format string   output format (default "table")
  -s, --server-url string      server url to direct commands
  -k, --x-api-key string       api key used to call rest service

Use "icav2 projectanalyses [command] --help" for more information about a command.
```

## Get CWL Analysis Input JSON

Given an analysis ID, return the input json used in the workflow launch.

### Help

```text
icav2 projectanalyses get-cwl-analysis-input-json --help
Usage:
    icav2 projectanalyses help
    icav2 projectanalyses get-cwl-analysis-input-json <analysis_id>

Description:
    Given an analysis ID, show the input json used to launch the pipeline.
    Future enhancements of this command will allow a user to 'defererence' the input json.

Options:
    <analysis_id>            Required, the analysis id

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectanalyses get-cwl-analysis-input-json abc--123456789
```

### Autocompletion

Use the `<tab>` command to get the analysis id

### GIF Example

:construction:

## Get CWL Analysis Output JSON

Collect the output json of a CWL Analysis


```text
icav2 projectanalyses get-cwl-analysis-output-json --help
Usage:
    icav2 projectanalyses help
    icav2 projectanalyses get-cwl-analysis-output-json <analysis_id>

Description:
    Given an analysis ID, show the output json at
    Future enhancements of this command will allow a user to 'defererence' the input json.

Options:
    <analysis_id>            Required, the analysis id

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example:
    icav2 projectanalyses get-cwl-analysis-output-json abc--123456789
```

### Autocompletion

Use the `<tab>` command to get the analysis id

### GIF Example

:construction:

## List Analysis Steps

```text
Usage:
    icav2 projectanalyses list-analysis-steps help
    icav2 projectanalyses list-analysis-steps <analysis_id>
                                              [--show-technical-steps]

Description:
    List analysis steps

Options:
    <analysis_id>                              Required, the id of the analysis
    --show-technical-steps                     Optional, Also list technical steps

Environment:
    ICAV2_ACCESS_TOKEN (optional, set as ~/.icav2/.session.ica.yaml if not set)
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, set as ~/.icav2/.session.ica.yaml if not set)


Example:
    icav2 projectanalyses list-analysis-steps <analysis_id>
```

### Example

List the steps of a running or completed analysis:

```bash
icav2 projectanalyses list-analysis-steps fc79803f-9ae4-4a04-ade7-d8d6bbb54aee
```

```text
Step Name                 Status     Start                 Duration
------------------------  ---------  --------------------  ---------
run_dragen_somatic_step   DONE       2023-03-15 09:16:02   1h 42m
run_dragen_qc_step        DONE       2023-03-15 10:58:11   11m
create_dummy_file_step    DONE       2023-03-15 11:09:30   3s
```

### Autocompletion

Use the `<tab>` command to get the analysis id


## Get Analysis Step Logs

```text
Usage:
    icav2 projectanalyses get-analysis-step-logs help
    icav2 projectanalyses get-analysis-step-logs <analysis_id>
                                                 (--step-name=<step_name>)
                                                 (--stdout | --stderr)
                                                 [--output-path=<output_file>]

Description:
    Given an analysis id and project id, print either the log stderr or log stdout to console or to an output file
    The step name can be collected by running cwl-ica icav2-list-analysis-steps.
    You can also use 'cwltool' as the step-name parameter to print the cwltool debug logs.

Options:
    <analysis_id>                              Required, the analysis id you wish to list logs of
    --step-name=<step_name>                    Required, the name of the step, use 'cwltool' to get the cwltool debug logs (maps to technical step id pipeline_runner.0)
    --stdout                                   Optional, get the stdout of a step
    --stderr                                   Optional, get the stderr of a step
                                               Must specify one (and only one of) --stdout and --stderr
    --output-path=<output_file>                Write output to file, otherwise written to stdout / console

Environment:
    ICAV2_ACCESS_TOKEN (optional, defaults to value in ~/.icav2/session.ica.yaml)
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, defaults to value in ~/.icav2/session.ica.yaml)


Example:
    icav2 projectanalyses get-analysis-step-logs abcd12345 --step-name bclconvert_run_step --stdout
    icav2 projectanalyses get-analysis-step-logs abcd12345 --step-name cwltool --stderr --output-path cwltool-debug-logs.txt
```

### Example

Fetch the stdout for a named step (use the step names reported by `list-analysis-steps`):

```bash
icav2 projectanalyses get-analysis-step-logs fc79803f-9ae4-4a04-ade7-d8d6bbb54aee \
  --step-name run_dragen_somatic_step \
  --stdout
```

```text
[2023-03-15 09:16:04] DRAGEN starting
[2023-03-15 09:16:04] Loading reference hash table ...
[2023-03-15 10:57:58] DRAGEN complete. Exit code 0
```

To capture the cwltool debug logs instead, pass `--step-name cwltool` and write them to a file:

```bash
icav2 projectanalyses get-analysis-step-logs fc79803f-9ae4-4a04-ade7-d8d6bbb54aee \
  --step-name cwltool \
  --stderr \
  --output-path cwltool-debug-logs.txt
```

### Autocompletion

Use the `<tab>` command to get the analysis id

## Gantt Plot

```text
Usage:
    icav2 projectanalyses gantt-plot help
    icav2 projectanalyses gantt-plot <analysis_id>
                                     [--output-path <output_plot_path>]

Description:
    Create a gantt plot for an analysis run

Options:
    <analysis_id>                              Required, the id of the analysis
    --output-path <output_plot_path>           Optional, The output path (should end in .png), otherwise the output is <analysis_id>.gantt.png

Environment:
    ICAV2_ACCESS_TOKEN (optional, set as ~/.icav2/.session.ica.yaml if not set)
    ICAV2_BASE_URL (optional, defaults to ica.illumina.com)
    ICAV2_PROJECT_ID (optional, set as ~/.icav2/.session.ica.yaml if not set)


Example:
    icav2 projectanalyses gantt-plot abc12345 --output-plot gantt.png
```

### Example

![gantt-plot](images/fc79803f-9ae4-4a04-ade7-d8d6bbb54aee.gantt.png)

:construction:

### Autocompletion

Use the `<tab>` command to get the analysis id