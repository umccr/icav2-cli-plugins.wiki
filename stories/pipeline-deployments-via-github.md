
## Pipeline Deployment and Analyses

We use a tag to push a release to GitHub (see [cwl-ica releases page][cwl_ica_releases_page] for more info).

## Set our project context in icav2

Context is set through a configured profile. If you have not set up the `playground_v2` profile
yet, configure the tenant once with `icav2 configure set-tenant <tenant_name>` (prompts for the
server URL and API key), then `icav2 configure set-profile playground_v2` (prompts for the tenant
name and project name). Then select the profile for this terminal session:

```bash
export ICAV2_PROFILE=playground_v2
```

All subsequent `icav2` commands in this terminal run against the `playground_v2` project. You can
confirm the context by listing the project root:

```bash
icav2 projectdata ls /
```



## Add pipeline to an ICAv2 Project

We can then create a pipeline on ICAv2 via the [create-cwl-pipeline-from-github-release][create_cwl_pipeline_from_github_release] projectpipeline subcommand.

```
dragen_somatic_pipeline_id="$( \
  icav2 projectpipelines create-cwl-pipeline-from-github-release \
    "https://github.com/umccr/cwl-ica/releases/tag/dragen-somatic-pipeline%2F4.0.3__1678788108" \
    --json | \
  jq --raw-output \
    '.pipeline_id' \
)"
```

```
Packing /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/workflow.cwl
Parsing 1 types from /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/schemas/fastq-list-row/1.0.0/fastq-list-row__1.0.0.yaml

--
Recursing into step /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/workflow.cwl:run_dragen_somatic_step
Parsing 1 types from /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/schemas/fastq-list-row/1.0.0/fastq-list-row__1.0.0.yaml

--
Recursing into step /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/workflow.cwl:create_dummy_file_step

--
Recursing into step /tmp/tmpx9gweg39/dragen-somatic-pipeline__4.0.3__1678788108/workflow.cwl:run_dragen_qc_step
2023-03-14 21:06:03,431 - INFO     - create_cwl_workflow_from_github_release - __call__                                 : LineNo. 129  - Successfully created pipeline with pipeline id '2e8e88a3-7c87-46e0-b838-314fb0f6d6e7' and pipeline code 'dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223'
```

And `dragen_somatic_pipeline_id` is set to "2e8e88a3-7c87-46e0-b838-314fb0f6d6e7"

## Create WES template

`create-wes-input-template` webscrapes information to collect inputs and cwltool overrides from GitHub.

See [create-wes-input-template wiki][create_wes_input_template] for more info.

```bash
icav2 projectpipelines create-wes-input-template \
  --user-reference "dragen_somatic_test_workflow" \
  --pipeline "${dragen_somatic_pipeline_id}" \
  --analysis-output "icav2://playground_v2/test_data/test_illumina_somatic_test_data/HCC1187/outputs/" \
  --output-template-yaml-path "dragen_somatic_test.input-wes.yaml"
```

Creates the file **dragen_somatic_test.input-wes.yaml** with the contents shown below.

<details>

<summary>Click to Expand!</summary>

```yaml
# Name of analysis
user_reference: dragen_somatic_test_workflow
# Inputs JSON Body
inputs:
    cnv_enable_self_normalization: false
    cnv_normal_b_allele_vcf:
        class: File
        location: icav2://project_id/path/to/file
    cnv_normal_cnv_vcf: false
    cnv_population_b_allele_vcf:
        class: File
        location: icav2://project_id/path/to/file
    cnv_somatic_enable_het_calling: false
    cnv_use_somatic_vc_baf: false
    cnv_use_somatic_vc_vaf: false
    dbsnp_annotation:
        class: File
        location: icav2://project_id/path/to/file
    dedup_min_qual: string
    enable_cnv: false
    enable_duplicate_marking: false
    enable_hla: false
    enable_hrd: false
    enable_map_align_output: false
    enable_rna: false
    enable_sv: false
    enable_tmb: false
    fastq_list:
        class: File
        location: icav2://project_id/path/to/file
    fastq_list_rows:
      - rgid: string
        rglb: string
        rgsm: string
        lane: string
        read_1:
            class: File
            location: icav2://project_id/path/to/file
        read_2:
            class: File
            location: icav2://project_id/path/to/file
    hla_allele_frequency_file:
        class: File
        location: icav2://project_id/path/to/file
    hla_bed_file:
        class: File
        location: icav2://project_id/path/to/file
    hla_min_reads: string
    hla_reference_file:
        class: File
        location: icav2://project_id/path/to/file
    hla_tiebreaker_threshold: string
    hla_zygosity_threshold: string
    lic_instance_id_location:
        class: File
        location: icav2://project_id/path/to/file
    output_directory: string
    output_file_prefix: string
    qc_coverage_ignore_overlaps: false
    qc_coverage_region_1:
        class: File
        location: icav2://project_id/path/to/file
    qc_coverage_region_2:
        class: File
        location: icav2://project_id/path/to/file
    qc_coverage_region_3:
        class: File
        location: icav2://project_id/path/to/file
    reference_tar:
        class: File
        location: icav2://project_id/path/to/file
    repeat_genotype_enable: false
    repeat_genotype_specs:
        class: File
        location: icav2://project_id/path/to/file
    repeat_genotype_use_catalog: default
    sample_sex: male
    sv_call_regions_bed:
        class: File
        location: icav2://project_id/path/to/file
    sv_discovery: false
    sv_enable_liquid_tumor_mode: false
    sv_enable_somatic_ins_tandup_hotspot_regions: false
    sv_exome: false
    sv_forcegt_vcf:
        class: File
        location: icav2://project_id/path/to/file
    sv_output_contigs: false
    sv_region: string
    sv_se_overlap_pair_evidence: false
    sv_somatic_ins_tandup_hotspot_regions_bed:
        class: File
        location: icav2://project_id/path/to/file
    sv_tin_contam_tolerance: string
    tmb_db_threshold: string
    tmb_vaf_threshold: string
    tumor_fastq_list:
        class: File
        location: icav2://project_id/path/to/file
    tumor_fastq_list_rows:
      - rgid: string
        rglb: string
        rgsm: string
        lane: string
        read_1:
            class: File
            location: icav2://project_id/path/to/file
        read_2:
            class: File
            location: icav2://project_id/path/to/file
    vc_af_call_threshold: string
    vc_af_call_threshold_mito: false
    vc_af_filter_threshold: string
    vc_af_filter_threshold_mito: string
    vc_callability_normal_thresh: string
    vc_callability_tumor_thresh: string
    vc_decoy_contigs: string
    vc_enable_af_filter: false
    vc_enable_baf: false
    vc_enable_decoy_contigs: false
    vc_enable_gatk_acceleration: false
    vc_enable_liquid_tumor_mode: false
    vc_enable_non_homref_normal_filter: false
    vc_enable_non_primary_allelic_filter: false
    vc_enable_orientation_bias_filter: false
    vc_enable_orientation_bias_filter_artifacts: string
    vc_enable_phasing: false
    vc_enable_roh: false
    vc_enable_triallelic_filter: false
    vc_enable_unequal_ntd: false
    vc_enable_vcf_output: false
    vc_hard_filter: string
    vc_hotspot_log10_prior_boost: string
    vc_max_reads_per_active_region: string
    vc_max_reads_per_raw_region: string
    vc_min_tumor_read_qual: string
    vc_remove_all_soft_clips: false
    vc_roh_blacklist_bed:
        class: File
        location: icav2://project_id/path/to/file
    vc_somatic_hotspots:
        class: File
        location: icav2://project_id/path/to/file
    vc_sq_call_threshold: string
    vc_sq_filter_threshold: string
    vc_target_bed:
        class: File
        location: icav2://project_id/path/to/file
    vc_target_bed_padding: string
    vc_target_coverage: string
    vc_tin_contam_tolerance: string
# Engine Parameters
engine_parameters:
    # analysis_storage_size: '' # Small  # Size of storage, one of Small, Medium or Large or pipeline default
    output_parent_folder_path: /test_data/test_illumina_somatic_test_data/HCC1187/outputs/
    user_tags: []
    technical_tags: []
    reference_tags: []
    cwltool_overrides: {}  # Available overrides keys are as follows:
      # workflow.cwl#dragen-somatic-pipeline--4.0.3/create_dummy_file_step
      # workflow.cwl#dragen-somatic-pipeline--4.0.3/run_dragen_qc_step
      # workflow.cwl#dragen-somatic-pipeline--4.0.3/run_dragen_somatic_step
```

</details>


## Update the inputs template

We can then update the template inputs to launch the workflow.

We use the URI schema `icav2://<project_name>/<path_to_data>` for locations.

```
inputs:
  # Input
  fastq_list_rows:
    - rgid: AAAAAAAA.CCCCCCCC.1.C0JD1ACXX.HCC1187BL
      rglb: HCC1187BL
      rgsm: HCC1187BL
      lane: 1
      read_1:
        class: File
        location: "icav2://playground_v2/Illumina DRAGEN Somatic Demo Data/HCC1187BL_S1_L001_R1_001.fastq.gz"
      read_2:
        class: File
        location: "icav2://playground_v2/Illumina DRAGEN Somatic Demo Data/HCC1187BL_S1_L001_R2_001.fastq.gz" 
  tumor_fastq_list_rows:
    - rgid: GGGGGGGG.TTTTTTTT.1.C0G5BACXX.HCC1187C
      rglb: HCC1187C
      rgsm: HCC1187C
      lane: 1
      read_1:
        class: File
        location: "icav2://playground_v2/Illumina DRAGEN Somatic Demo Data/HCC1187C_S1_L001_R1_001.fastq.gz"
      read_2:
        class: File
        location: "icav2://playground_v2/Illumina DRAGEN Somatic Demo Data/HCC1187C_S1_L001_R2_001.fastq.gz"
  # Output options
  output_directory: HCC1187_dragen_somatic
  output_file_prefix: HCC1187C
  # Reference inputs
  reference_tar:
    class: File
    location: icav2://playground_v2/reference_data/dragen_hash_tables/v8-r2/hg38-alt-masked-cnv-hla-rna-8-r2.0-1.tar.gz
  # Parameter options
  enable_duplicate_marking: true
  enable_map_align_output: true
  enable_sv: true
```

## Launch the analysis

```shell
dragen_somatic_analysis_id="$( \
  icav2 projectpipelines start-wes \
    --launch-yaml dragen_somatic_test.input-wes.yaml \
    --create-analysis-json-output-path launch_somatic_analysis.json \
    --pipeline "${dragen_somatic_pipeline_id}" \
    --json | \
  jq --raw-output \
   '.analysis_id' \
)"
```

Yields

```
2023-03-15 09:15:14,691 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 218  - Dereferencing input json and collecting mount paths
2023-03-15 09:15:26,277 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 222  - Populating empty engine parameters (if any)
2023-03-15 09:15:29,664 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 229  - Creating CWL Analysis object
2023-03-15 09:15:29,672 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 235  - Dumping launch analysis payload to launch_somatic_analysis.json
2023-03-15 09:15:29,673 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 241  - Launching analysis
2023-03-15 09:15:35,865 - INFO     - launch_cwl_wes            - launch_workflow                          : LineNo. 247  - Successfully launched analysis pipeline '2e8e88a3-7c87-46e0-b838-314fb0f6d6e7' with analysis id 'fc79803f-9ae4-4a04-ade7-d8d6bbb54aee' and user reference 'dragen_somatic_test_workflow'
```

With _dragen_somatic_analysis_id_ set to _fc79803f-9ae4-4a04-ade7-d8d6bbb54aee_

This also creates the file _launch_somatic_analysis_json.json_ file from the 
*--create-analysis-json-output-path* parameter that represents the
payload used to create the analysis.  

This is helpful for reproducibility and is shown below

<details>

<summary>Click to expand!</summary>

```json
{
  "userReference": "dragen_somatic_test_workflow",
  "pipelineId": "2e8e88a3-7c87-46e0-b838-314fb0f6d6e7",
  "tags": {
    "technicalTags": [],
    "userTags": [],
    "referenceTags": []
  },
  "activationCodeDetailId": "e35494c2-0dd0-4106-9d1a-289435430a7a",
  "analysisInput": {
    "objectType": "JSON",
    "inputJson": "{\"fastq_list_rows\": [{\"rgid\": \"AAAAAAAA.CCCCCCCC.1.C0JD1ACXX.HCC1187BL\", \"rglb\": \"HCC1187BL\", \"rgsm\": \"HCC1187BL\", \"lane\": 1, \"read_1\": {\"class\": \"File\", \"location\": \"91834572-7104-432f-b451-35fe08649d72/fil.661921d888f54484ea2608d9ba754d71/HCC1187BL_S1_L001_R1_001.fastq.gz\"}, \"read_2\": {\"class\": \"File\", \"location\": \"91834572-7104-432f-b451-35fe08649d72/fil.0ffd1efde3144c86ea2808d9ba754d71/HCC1187BL_S1_L001_R2_001.fastq.gz\"}}], \"tumor_fastq_list_rows\": [{\"rgid\": \"GGGGGGGG.TTTTTTTT.1.C0G5BACXX.HCC1187C\", \"rglb\": \"HCC1187C\", \"rgsm\": \"HCC1187C\", \"lane\": 1, \"read_1\": {\"class\": \"File\", \"location\": \"91834572-7104-432f-b451-35fe08649d72/fil.0467ac3086c74690ea2708d9ba754d71/HCC1187C_S1_L001_R1_001.fastq.gz\"}, \"read_2\": {\"class\": \"File\", \"location\": \"91834572-7104-432f-b451-35fe08649d72/fil.530da2cdef6d406a880808d9ba754e71/HCC1187C_S1_L001_R2_001.fastq.gz\"}}], \"output_directory\": \"HCC1187_dragen_somatic\", \"output_file_prefix\": \"HCC1187C\", \"reference_tar\": {\"class\": \"File\", \"location\": \"9c20aeb0-f780-4e9a-ac42-739b30ed91f3/fil.18ae42e5a47a4234647e08dab151ef75/hg38-alt-masked-cnv-hla-rna-8-r2.0-1.tar.gz\"}, \"enable_duplicate_marking\": true, \"enable_map_align_output\": true, \"enable_sv\": true}",
    "mounts": [
      {
        "dataId": "fil.661921d888f54484ea2608d9ba754d71",
        "mountPath": "91834572-7104-432f-b451-35fe08649d72/fil.661921d888f54484ea2608d9ba754d71/HCC1187BL_S1_L001_R1_001.fastq.gz"
      },
      {
        "dataId": "fil.0ffd1efde3144c86ea2808d9ba754d71",
        "mountPath": "91834572-7104-432f-b451-35fe08649d72/fil.0ffd1efde3144c86ea2808d9ba754d71/HCC1187BL_S1_L001_R2_001.fastq.gz"
      },
      {
        "dataId": "fil.0467ac3086c74690ea2708d9ba754d71",
        "mountPath": "91834572-7104-432f-b451-35fe08649d72/fil.0467ac3086c74690ea2708d9ba754d71/HCC1187C_S1_L001_R1_001.fastq.gz"
      },
      {
        "dataId": "fil.530da2cdef6d406a880808d9ba754e71",
        "mountPath": "91834572-7104-432f-b451-35fe08649d72/fil.530da2cdef6d406a880808d9ba754e71/HCC1187C_S1_L001_R2_001.fastq.gz"
      },
      {
        "dataId": "fil.18ae42e5a47a4234647e08dab151ef75",
        "mountPath": "9c20aeb0-f780-4e9a-ac42-739b30ed91f3/fil.18ae42e5a47a4234647e08dab151ef75/hg38-alt-masked-cnv-hla-rna-8-r2.0-1.tar.gz"
      }
    ],
    "dataIds": [
      "fil.661921d888f54484ea2608d9ba754d71",
      "fil.0ffd1efde3144c86ea2808d9ba754d71",
      "fil.0467ac3086c74690ea2708d9ba754d71",
      "fil.530da2cdef6d406a880808d9ba754e71",
      "fil.18ae42e5a47a4234647e08dab151ef75"
    ]
  },
  "analysisStorageId": "6e1b6c8f-f913-48b2-9bd0-7fc13eda0fd0",
  "outputParentFolderId": "fol.2fc7f22dba8140efea0e08db1f5bf54e"
}
```

</details>

*** A few hours later ***

## Looking at the analysis 

### List the analysis steps

```
icav2 projectanalyses list-analysis-steps "${dragen_somatic_analysis_id}"
```

Shows us

<details>

<summary>Click to expand!</summary>

```json
[
  {
    "name": "create_dummy_file_step",
    "status": "DONE",
    "queue_date": "2023-03-14T10:47:25Z",
    "start_date": "2023-03-14T10:50:34Z",
    "end_date": "2023-03-14T10:50:34Z"
  },
  {
    "name": "run_dragen_somatic_step",
    "status": "DONE",
    "queue_date": "2023-03-14T10:47:26Z",
    "start_date": "2023-03-14T10:52:38Z",
    "end_date": "2023-03-14T11:26:14Z"
  },
  {
    "name": "run_dragen_qc_step",
    "status": "DONE",
    "queue_date": "2023-03-14T11:30:33Z",
    "start_date": "2023-03-14T11:34:18Z",
    "end_date": "2023-03-14T11:34:36Z"
  }
]
```

</details>

### View the cwltool logs

We recommend redirecting the output of this command into _less_ pipe or writing to a file

```
icav2 projectanalyses get-analysis-step-logs "${dragen_somatic_analysis_id}" \
  --step-name cwltool \
  --stderr | \
head
```

You can also use the `--output-path` parameter to write this directly to a file.  

**Note** If piping into the less command use the -R parameter for less to enable colour highlighting.  

### Get stdout from the dragen step

```shell
icav2 projectanalyses get-analysis-step-logs "${dragen_somatic_analysis_id}" \
  --step-name run_dragen_somatic_step \
  --stdout | \
tail
```

Yields 

```
RUN TIME                                                                     Time sorting and marking duplicates                               00:15:50.384   950.38
RUN TIME                                                                     Time DRAGStr calibration                                          00:00:14.688   14.69
RUN TIME                                                                     Time saving map/align output                                      00:15:52.862   952.86
RUN TIME                                                                     Time variant calling                                              00:15:52.344   952.34
RUN TIME                                                                     Time partitioning                                                 00:06:06.644   366.64
RUN TIME                                                                     Time structural variant calling                                   00:07:28.373   448.37
RUN TIME                                                                     Total runtime                                                     00:32:55.396   1975.40
==================================================================
DRAGEN finished normally
```

### Produce a gantt-chart of the analysis

Lets create a gantt-chart to show the time spent in each step of the analysis

```shell
icav2 projectanalyses gantt-plot "${dragen_somatic_analysis_id}" \
  --output-path "${dragen_somatic_analysis_id}.gantt.png"
```

Which gives us the following image

![](images/fc79803f-9ae4-4a04-ade7-d8d6bbb54aee.gantt.png)

## Finding the output data

:construction: 

We can (usually) view the output paths by using the output-json

Unfortunately there appears to be a bug in the latest release that means we cannot view the
output data from the analyses. Tracking at https://github.com/umccr-illumina/ica_v2/issues/131

```
icav2 projectanalyses get-cwl-analysis-output-json "${dragen_somatic_analysis_id}" 
```

Which yields

<details>

<summary>Click to expand! </summary>

```json
null
```
</details>

If we wish to find a file in the output directory we can use the `projectdata find` subcommand.  

Since we set the output parent folder path to _/test_data/test_illumina_somatic_test_data/HCC1187/outputs/_ and the user reference to _dragen_somatic_test_workflow_, 
we can use the output parent folder path as the data path and then the user reference in the name parameter since the output folder will start with the user reference. 

```
icav2 projectdata find /test_data/test_illumina_somatic_test_data/HCC1187/outputs/ \
  --time \
  --reverse \
  --type FOLDER \
  --name "dragen_somatic_test_workflow*" \
  --max-depth 1 \
  --creator "Alexis Lucattini"
```

Yields

```
/test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/
```

Let's have a look at the contents of our output directory.

```
icav2 projectdata ls /test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/
```

Yields

```
/test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/_manifest.json
/test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/_tags.json
/test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/HCC1187_dragen_somatic/
/test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/HCC1187C_dragen_somatic_multiqc/
```

> Note: Use autocompletion on projectdata ls subcommand to tab your way through the data outputs 


We can use `projectdata view` to take a preview of our output data (even bam files!)

```
icav2 projectdata view /test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/HCC1187_dragen_somatic/HCC1187C_tumor.bam | \
samtools view | \
head -n2
```

Yields

```
HSQ1003:85:C0G5BACXX:1:2103:2732:110109 99      chr1    10001   0       101M    =       10045   145     TAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTACCCCTACCC   CCCFFFFFHHGGHJFIBHIIIIJJJJJI9FEFEIJIEIJJBHHIJIIICG@HGIC9DEGIEEEHFB@BCEBA(5(,;5(5(5<9(9(5<(+9((82+2(28     RG:Z:GGGGGGGG.TTTTTTTT.1.C0G5BACXX.HCC1187C     AS:i:91 XS:i:91 NM:i:2  sd:f:0.02
HSQ1003:85:C0G5BACXX:1:1105:12425:49163 99      chr1    10001   0       66M1I20M14S     =       10201   247     TAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTAACCCTTACCCATAACCCTAACCATAACCCTACCCCTTAACCCATA   CCCFFFFFHHHHHIIJJIIJJFGEAEHDIIGFGGIJCFGHEI888(9C2==@;C93=;;;(.?)7?))))6;(;(,;((((5>>925(5<<2+4(4:<(((     RG:Z:GGGGGGGG.TTTTTTTT.1.C0G5BACXX.HCC1187C     AS:i:69 XS:i:75 NM:i:3  sd:f:0.022
```


## Downloading the output data

We can use `projectdata s3-sync-download` if we also have write permissions to the project since
aws s3 sync also needs write permissions in the source directory.  

If we do NOT have write permissions we can run `projectdata create-download-script`.


### Using s3-sync-download

```
icav2 projectdata s3-sync-download \
  /test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/ \
  test_dragen_somatic_outputs/
```

This would start downloading 74 Gb, so proceed with caution!

### Using create-download-script

This generates a shell script with a list of presigned urls. We have the option encrypt the presigned urls for a 
certain keybase user or team OR provide a public key to encrypt the presigned urls with.  

The output shell script will also validate output checksums and can decompress ora files when executed.  

```
icav2 projectdata create-download-script \
  /test_data/test_illumina_somatic_test_data/HCC1187/outputs/dragen_somatic_test_workflow-dragen-somatic-pipeline__4_0_3__1678788108--20230314210601--1685108629e32740264409f77bb53223-543ba7a8-48e5-41fe-a1a1-c7bbdc1b812d/ \
  --name test_dragen_somatic
```


Creates the file

```
icav2-download-script-test_dragen_somatic-2023-03-15-014337.sh
```

We can even run the help command on this script!

```
bash icav2-download-script-test_dragen_somatic-2023-03-15-014337.sh --help
```

Which yields

```
icav2-download-script-test_dragen_somatic-2023-03-15-014337.sh (--download-path </path/to/local/directory)
                                               [--private-key </path/to/private_key> | --keybase]
                                               [--num-parallel-jobs]
                                               [--skip-checksum]
                                               [--decompress-ora]
                                               [--orad-threads-per-job <number>]
                                               [--help]

Description:
Download test_dragen_somatic data from ICAv2, this script expires on 2023-03-22-014337.

Please ensure you have 74.68 GiB available on your destination drive.

Options:
  -d | --download-path:        Path to download data to, note the parent of this directory must exist.
                               A trailing slash on this parameter value will have no affect on the download directory structure.
                               Given a relative subdirectory path is foo/ with file bar.txt and a --download-path value of 'hop/skip/jump', the
                               file bar.txt will be downloaded to hop/skip/jump/foo/bar.txt.
  -p | --private-key:          Path to private key, used to decrypt data
  --keybase:                   Use keybase to decrypt data.
                               (Note please specify one and only one of --keybase and --private-key)
  -j | --num-parallel-jobs:    Number of parallel downloads,
                               You may also provide a percentage (75%) which spawns <pct> * Num System CPUs (Default '75%')
  -s | --skip-checksum:        Do not calculate the etag value of the local file to compare to the source etag.
  --decompress-ora:            Decompress ORA files as they come in
  --orad-threads-per-job:      Number of threads to use per job to decompress ora files
  --help:                      Print this message
```



[cwl_ica_releases_page]: https://github.com/umccr/cwl-ica/releases
[create_cwl_pipeline_from_github_release]: https://github.com/umccr/icav2-cli-plugins/wiki/ProjectPipelines#create-cwl-pipeline-from-github-release
[create_wes_input_template]: https://github.com/umccr/icav2-cli-plugins/wiki/ProjectPipelines#create-wes-input-template
[start_wes]: https://github.com/umccr/icav2-cli-plugins/wiki/ProjectPipelines#start-wes
