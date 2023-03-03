## Pipeline Deployment via GitHub

We use a tag to push a release to GitHub (see [cwl-ica releases page][cwl_ica_releases_page] for more info).

:construction: THIS IS A WORK IN PROGRESS AND WILL LIKELY CHANGE SOON :construction:

## Enter our project in icav2

Use the wrapper to enter our project

```bash
icav2 projects enter playground_v2
```

```
ICAV2_PROJECT_ID env var now set to '9c20aeb0-f780-4e9a-ac42-739b30ed91f3'
```

## Add pipeline to an ICAv2 Project

We can then create a pipeline on ICAv2 via the [create-cwl-workflow-from-github-release][create_cwl_workflow_from_github_release] projectpipeline subcommand.

```
icav2 projectpipelines create-cwl-workflow-from-github-release \
    "https://github.com/umccr/cwl-ica/releases/tag/dragen-pon-qc%2F3.9.3__1673314733"
```

```
Packing /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflow.cwl
Parsing 1 types from /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/schemas/fastq-list-row/1.0.0/fastq-list-row__1.0.0.yaml

--
Recursing into step /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflow.cwl:run_dragen_somatic_step
Parsing 1 types from /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/schemas/fastq-list-row/1.0.0/fastq-list-row__1.0.0.yaml

--
Recursing into step /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflow.cwl:ghif_qc_workflow

--
Recursing into step /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl:samtools_stats_step

--
Recursing into step /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl:calculate_coverage_step

--
Recursing into step /tmp/tmpgwa_75gw/dragen-pon-qc__3.9.3__1673314733/workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl:custom_stats_qc_step
2023-01-31 15:25:44,880 - INFO     - create_cwl_workflow_from_github_release - __call__                                 : LineNo. 121  - Successfully created pipeline with pipeline id 14c350fc-53d5-4575-94f0-2aa6e664ea35 and pipeline code dragen-pon-qc__3_9_3__1673314733--20230131152542--dee94d92534d5936610c0d57893e84ad
- Successfully created pipeline with pipeline id 14c350fc-53d5-4575-94f0-2aa6e664ea35 and pipeline code dragen-pon-qc__3_9_3__1673314733--20230131152542--dee94d92534d5936610c0d57893e84ad
```

## Create WES template

Webscrapes information to collect inputs and overrides from GitHub

```yaml
icav2 projectpipelines create-cwl-wes-input-template \
  --user-reference "DragenPONQCWorkflowTest" \
  --pipeline-id "14c350fc-53d5-4575-94f0-2aa6e664ea35" \
  --output-template-yaml-path "dragen_pon_qc_workflow_test.input-wes.yaml"
```

Creates the file **dragen_pon_qc_workflow_test.input-wes.yaml** with the contents shown below.

<details>

<summary>Click to Expand!</summary>

```yaml
# Name of analysis
user_reference: DragenPONQCWorkflowTest
# Inputs JSON Body
inputs:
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
  cov_threshold: string
  coverage:
    - string
  dbsnp_annotation:
    class: File
    location: icav2://project_id/path/to/file
  enable_cnv: false
  enable_duplicate_marking: false
  enable_hla: false
  enable_hrd: false
  enable_sv: false
  enable_tmb: false
  filtering_flag: string
  gc_depth: string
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
  id: string
  insert_size: string
  lic_instance_id_location:
    class: File
    location: icav2://project_id/path/to/file
  log_level: string
  map_quality: string
  most_inserts: string
  out_directory:
    class: Directory
    location: icav2://project_id/path/to/dir/
  output_directory: string
  output_file_prefix: string
  output_filename: string
  output_json: string
  output_json_filename: string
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
  read_length: string
  ref_seq:
    class: File
    location: icav2://project_id/path/to/file
  reference_tar:
    class: File
    location: icav2://project_id/path/to/file
  remove_dups: false
  remove_overlaps: false
  required_flag: string
  sample_id: string
  sample_sex: male
  sample_source: string
  script:
    class: File
    location: icav2://project_id/path/to/file
  sparse: false
  split: string
  split_prefix: string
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
  target_regions:
    class: File
    location: icav2://project_id/path/to/file
  threads: string
  tmb_db_threshold: string
  tmb_vaf_threshold: string
  trim_quality: string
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
  vc_af_filter_threshold: string
  vc_callability_normal_thresh: string
  vc_callability_tumor_thresh: string
  vc_decoy_contigs: string
  vc_enable_af_filter: false
  vc_enable_baf: false
  vc_enable_decoy_contigs: false
  vc_enable_gatk_acceleration: false
  vc_enable_liquid_tumor_mode: false
  vc_enable_non_homref_normal_filter: false
  vc_enable_phasing: false
  vc_enable_roh: false
  vc_enable_triallelic_filter: false
  vc_enable_vcf_output: false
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
  # output_folder_path: '' # /path/to/output/dir/  # Where to place the icav2 outputs
  user_tags: []
  technical_tags: []
  reference_tags: []
  cwltool_overrides: {} # Available overrides keys are as follows:
  # workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl#ghif-qc--1.0.1/calculate_coverage_step
  # workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl#ghif-qc--1.0.1/custom_stats_qc_step
  # workflows/ghif-qc/1.0.1/ghif-qc__1.0.1.cwl#ghif-qc--1.0.1/samtools_stats_step
  # workflow.cwl#dragen-pon-qc--3.9.3/run_dragen_somatic_step
```

</details>



## Start WES analysis

We can then update the template inputs to launch the workflow.

We use the URI schema `icav2://<project_name>/<path_to_data>` for locations.

```
inputs:
  # Input 
  sample_id: MDX210480_L2200058
  sample_source: UMCCR
  tumor_fastq_list_rows:
    - rgid: AGTACTCC.AACAGGTT.1.220121_A00130_0198_AHWJJ7DSX2.MDX210480_L2200058
      rglb: L2200058
      rgsm: MDX210480
      lane: 1
      read_1:
        class: File
        location: icav2://playground_v2/dragen_pon_testing/fastq/220121_A00130_0198_AHWJJ7DSX2/202201228c7a0afc/WGS_TsqNano/MDX210480_L2200058_S3_L001_R1_001.fastq.gz
      read_2:
        class: File
        location: icav2://playground_v2/dragen_pon_testingfastq/220121_A00130_0198_AHWJJ7DSX2/202201228c7a0afc/WGS_TsqNano/MDX210480_L2200058_S3_L001_R2_001.fastq.gz
  # Output options
  output_directory: MDX210480_L2200058_dragen
  output_file_prefix: MDX210480
  # Reference inputs
  ref_seq:
    class: File
    location: icav2://playground_v2/qc_reference_data/ghif/hg38_alt_aware_nohla.fa
  reference_tar:
    class: File
    location: icav2://playground_v2/reference-data/dragen_hash_tables/v8/hg38/altaware-cnv-anchored/hg38-v8-altaware-cnv-anchored.tar.gz
  target_regions:
    class: File
    location: icav2://playground_v2/qc_reference_data/ghif/Targets_Homo_sapiens_assembly38_autosomes.txt    
  # Parameter options
  enable_duplicate_marking: true
  enable_sv: true
  filtering_flag: 2304
  script:
    class: File
    location: https://raw.githubusercontent.com/skanwal/wgs-sample-qc/main/calculate_coverage.py
```



Which launches the analysis 


[cwl_ica_releases_page]: 
[create_cwl_workflow_from_github_release]: 
