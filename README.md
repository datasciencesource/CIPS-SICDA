# CIPS-SICDA: scripts, data and reproduction materials

> **All materials are in `CIPS-SICDA_revision1.zip`.** Download it and extract it;
> the folder layout and commands below refer to the extracted `scripts/` folder.
> The original 60-run submission is kept in `archive/original_submission/`.

This repository holds the pipeline scripts, schedules, run records, security-test records, monitoring
records, prediction file and analysis scripts behind the manuscript:

> Ho, M., Ang, S., Huy, S., & Janarthanan, M. *Cybersecurity-Integrated Protection Strategy Selection for
> Infrastructure-Constrained Data Analytics* (CIPS-SICDA). Submitted to *Big Data and Computing Visions*.

CIPS-SICDA selects among four cumulative protection strategies for a Big Data pipeline
(remote MySQL → Sqoop → HDFS → PySpark → local MySQL):

| Strategy | Adds |
|---|---|
| S0 | Baseline protection: network access restriction, authentication, source-table validation |
| S1 | SHA-256 hash chain verified against a trusted reference digest |
| S2 | AES-256-GCM file-level authenticated encryption (run-bound associated data, nonce registry) |
| S3 | HDFS availability check, destination connectivity check, security-event logging |

Two experimental campaigns were run:

- **Campaign 1 (C1):** 120 runs, 10 sessions, 14–15 Dec 2026; Small, Medium and Large workloads;
  strategies interleaved in a 4 × 4 Williams Latin-square order.
- **Campaign 2 (C2):** 56 runs, 16 Dec 2026. Part A: new 1,000,000-record workload on the normal VM
  (20 runs). Part B: Medium, 1M and Large on a reduced VM with 2 vCPUs and 3,072 MiB (36 runs).

## Repository layout

```
.
├── README.md
├── c1/                         Campaign 1 (scripts as frozen after the campaign)
│   ├── c1_sqoop_ingestion.py   Script 1: remote MySQL → Sqoop → HDFS; hashing/encryption by strategy
│   ├── c1_pyspark_hdfs_to_mysql.py  Script 2: HDFS → verify/decrypt → PySpark → local MySQL
│   ├── run_campaign1.py        Session manager: runs the schedule, logs, retries network failures
│   ├── c1_security_suite.py    34 ALLOW/DENY tests (E01–E17), run after every session
│   ├── c1_schedule.csv         120-run Williams schedule
│   ├── c1_env_template.sh      Environment template (no secrets)
│   └── c1_results/             Run records, logs and test records (see below)
├── c2/                         Campaign 2
│   ├── c2_*.py, run_campaign2.py, c2_security_suite.py   Same pipeline with C2 additions
│   ├── make_c2_schedule.py     Builds c2_schedule.csv (seeded, reproducible)
│   ├── make_c2_predictions.py  Builds c2_predictions.json from C1 data only
│   ├── c2_schedule.csv, c2_env.sh
│   └── c2_results/             Run records, logs, test records, vmstat logs, predictions
├── analysis/
│   └── reproduce_tables.py     Recomputes Tables 4–8 and all Friedman statistics
├── figures/                    Scripts that redraw Figures 1–5, plus PNG/SVG outputs
└── SHA256SUMS.txt              Checksums of every CSV and JSON record (`sha256sum -c SHA256SUMS.txt`)
```

## Software environment (Section 4.1)

| Component | Version / setting |
|---|---|
| Host | Apple M4 Mac, UTM 4.7.5 |
| Guest OS | Ubuntu 24.04.4 LTS (aarch64) |
| VM (normal) | 4 vCPUs, 4,096 MiB memory, 3.8 GiB swap file, 62 GB disk |
| VM (C2 Part B) | 2 vCPUs, 3,072 MiB memory |
| Hadoop | 2.10.2, single node, replication factor 1 |
| Sqoop | 1.4.7 |
| Spark / PySpark | 3.5.9 on Java 11 |
| Python | 3.12.3 (`cryptography` library for AES-GCM) |
| MySQL | 8.0.46, Connector/J 8.4.0 |
| Spark setting | `spark.sql.inMemoryColumnarStorage.batchSize=1000` |

Analysis and figure scripts need Python 3 with `pandas`, `numpy`, `scipy` and `matplotlib`.

## Reproducing the reported results (no lab needed)

```bash
# Tables 4–8 and the Friedman tests (writes Table4.csv … Table8.csv, Friedman.csv)
python3 analysis/reproduce_tables.py \
    c1/c1_results/c1_runs.csv \
    c1/c1_results/security_tests.csv \
    c2/c2_results/security_tests.csv  out/

# Figures 1–5 (run inside figures/; Figure 5 reads the C1 run records)
cd figures
python3 fig1_workflow.py; python3 fig2_selection.py; python3 fig3_comparisons.py; python3 fig4_stages.py
python3 fig5_results.py ../c1/c1_results/c1_runs.csv     # also writes Fig5a/Fig5b_plotted_values.csv
```

Every value in Chapter 5 can be traced to these files:

| Results | Source |
|---|---|
| Tables 4–7, Figure 5, Sections 5.1–5.3 | `c1/c1_results/c1_runs.csv` |
| Table 8, Section 5.4 | `c1/c1_results/security_tests.csv` + `c2/c2_results/security_tests.csv` |
| Table 9, Section 5.5 | `c2/c2_results/c2_runs.csv` (Part A: `A_vCPU = 4`; Part B: `A_vCPU = 2`), `vmstat_s4.log`, `vmstat_s5.log` |
| Table 11, Section 5.7 | `c2/c2_results/c2_predictions.json` against `c2_runs.csv` |

### Prediction file integrity

`c2_predictions.json` was created from Campaign 1 data on 15 Dec 2026 at 16:46 (+07:00), before the first
Campaign 2 run. It stores the SHA-256 of its input and of its own content:

```bash
sha256sum c1/c1_results/c1_runs.csv
# expected: 3b650685059cc031a9ccedd3514e3c7ccff83b60661f825cd671e174cb5a9ee4  (= input_sha256 in the JSON)
```

## Run records

Each campaign's `*_runs.csv` has one row per analysed run (Instrument 1):

- **Part A** – run identification: experiment ID, session, round, order in round, strategy, workload, attempt
- **Part B** – performance and resources: end-to-end and script-based time, every stage time,
  cumulative level times (`B_S{k}_Script_{1,2}_seconds`), Spark startup/cleanup, throughput,
  process CPU time and peak RSS, whole-machine CPU and memory, HDFS raw/protected/total size, temporary files
- **Part C** – execution status, retries, errors, abnormal conditions
- **Part D** – output verification, including source and destination SHA-256 content digests

Other files in `c*_results/`:

| File / folder | Contents |
|---|---|
| `*_progress.csv` | Every attempt with start/end time and status (including failed first attempts) |
| `*_sqoop_*.json`, `*_pyspark_*.json` | Full per-script result record of every attempt |
| `*_session_*.json` | Environment snapshot taken at the start of each session |
| `*_source_digest_*.json` | Canonical SHA-256 digest of each source table |
| `logs/session_N/` | Console output of both scripts for every run |
| `security_tests.csv` | 578 test executions (17 suites × 34 tests) with expected/observed outcome and timestamps |
| `security_logs/session_N/` | Per-test logs (510 files; the first suites of C1 Sessions 1 and 6 were repeated and their logs overwritten) |
| `*_nonce_registry.txt` | (key fingerprint, nonce) pairs used, for the nonce-reuse check |
| `*_audit.log` | S3 security-event log |
| `c2_results/vmstat_s4.log`, `vmstat_s5.log` | `vmstat -t 5` during C2 Part B Sessions 4 and 5 |
| `c2_results/archive_session4_overlap/` | A discarded first attempt at C2 Session 4 (overlapping runs); not analysed |
| `c1_results/lab_notes.txt` | Notes on interruptions, retries and discarded sessions |

## Running the experiments

The pipeline needs the remote source database, Hadoop, Sqoop, Spark and a local MySQL as listed above.

1. **Environment.** Copy the template, fill in the values, and keep the copy private:
   ```bash
   cp c1/c1_env_template.sh /root/c1_env.sh && chmod 600 /root/c1_env.sh
   source /root/c1_env.sh          # C2: source c2/c2_env.sh (it sources /root/c1_env.sh)
   ```
   The AES key was generated once with `openssl rand -base64 32`.
2. **HDFS folders:** `hdfs dfs -mkdir -p /security_lab/c1/{s1,s2,s3}` (and `/security_lab/c2/...`).
3. **One session** (12 runs, 60 s cooldown between runs; resumable after interruption):
   ```bash
   python3 c1/run_campaign1.py --session 1 --dry-run   # show the plan
   python3 c1/run_campaign1.py --session 1
   python3 c1/c1_security_suite.py --session 1         # after the session's runs
   ```
   Campaign 2 Part B used `python3 c2/run_campaign2.py --session N --run-timeout 60 --resource-failures-final`.
4. **Before Campaign 2:** `python3 c2/make_c2_schedule.py` and `python3 c2/make_c2_predictions.py`.

The virtual machine was rebooted and all services restarted before every session.

## Script versions and changes made for public release

The scripts are the versions frozen after each campaign (`~/c1_final` on the C1 VM, and the C2 folder).
Each run record stores the SHA-256 of the pipeline script that produced it (`environment.script_sha256`
in every `*_sqoop_*.json` and `*_pyspark_*.json`). The original files have these fingerprints:

| Script | SHA-256 of the original | Runs that used it |
|---|---|---|
| `c1/c1_sqoop_ingestion.py` | `cbb8b13f3d1aa0fa6fc2c3024a72472397c8679b3d5d52271b438134e9ad8937` | all 128 C1 Script-1 attempts |
| `c1/c1_pyspark_hdfs_to_mysql.py` | `068500f248a6500cc702e66f988a5b215134eaff92549c25dc74ddfabadeea8a` | all 120 C1 Script-2 runs |
| `c1/run_campaign1.py` | `0ed53539bc4e64d00b4989761939e58046916150ce312e919e0b6db33e272731` | C1 manager |
| `c1/c1_security_suite.py` (named `security_suite.py` on the VM) | `37d524d60aa2ba92753d393232df666b0dc826534972a2aef97d1bd87f700786` | C1 security suites |
| `c2/c2_sqoop_ingestion.py` | `39de204c46db804fe6d31dcec10968f80f594dac8bbab5ef493b47b759e45490` | all C2 Script-1 attempts |
| `c2/c2_pyspark_hdfs_to_mysql.py` | `a0cb07085c5afaf8adbf8f3f55256946269ded6d98bff59a1a6f92912d8fffb8` | all C2 Script-2 runs |
| `c2/run_campaign2.py` | `b987fe0991cf0ebce2f61b55a50b90ed49a88f7124e2f9885275a2ed036c88e5` | C2 manager |
| `c2/c2_security_suite.py` | `a27be2123729abfd293f6a03b9d21d71dc2de89b031e3895cbfe1ddd25003604` | C2 security suites |
| `c2/make_c2_predictions.py` | `f06adf65db5ccb8dd9537b72c49dbd0588d3bb334f13fc167eb94f61bb0105de` | prediction file |
| `c2/make_c2_schedule.py` | `bef5370ef5da3d5b1e3a8ad16c537a899505aae059a23d0f39fb0c61d83c52ec` | C2 schedule |

Changes for public release:

- In `c1_sqoop_ingestion.py`, `c2_sqoop_ingestion.py` and `run_campaign2.py`, the remote database host,
  database name and user, which were written into the code, are now read from `REMOTE_DB_HOST`,
  `REMOTE_DB_NAME` and `REMOTE_DB_USER`. Nothing else was changed, so these three files differ from the
  fingerprints above only in those lines. All other scripts are byte-for-byte the originals.
- In the logs and records, the remote server address is replaced by `<remote-db-host>`, the remote
  database/user name by `<remote-db>`, and the researchers' mobile-network IP addresses by `<client-ip>`.
  No measured value was changed; `c1_runs.csv`, `c2_runs.csv` and `c2_predictions.json` contain none of
  these and are unmodified.
- Trial runs made before Campaign 1 (`--test` mode) were removed; they were never part of the analysed data.
- Passwords and the AES key were never stored in this repository.

## Citation

If you use these materials, please cite the article above. Repository:
<https://github.com/datasciencesource/CIPS-SICDA>
