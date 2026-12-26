# RuntimeGuard experimental data

Data for *RuntimeGuard: Authorization Continuity for Kubernetes Workloads*.

[Results index](results.csv) · [Figures 3–6](figures/) · [Supplement S1 and Tables S1–S5](supplement/S1/) · [SHA-256 checksums](SHA256SUMS)

Each identifier in the index maps to a directory under `experiments/RQn/`. CSV files use UTF-8, a header row and a decimal point. Blank measurements are unavailable or inapplicable. An observed zero is recorded as zero.

| Question | Measurements |
| --- | --- |
| [RQ1](experiments/RQ1/) | Policy activation and startup latency |
| [RQ2](experiments/RQ2/) | Policy enforcement, concurrent updates and application workloads |
| [RQ3](experiments/RQ3/) | Event counts, recovery and monitor liveness |
| [RQ4](experiments/RQ4/) | Revocation, authorization freshness, identity and integrity |
| [RQ5](experiments/RQ5/) | Scaling, sustained activity and CPU cost |
| [RQ6](experiments/RQ6/) | Confidential inference on an H100, attestation and key release |

## Sustained load

[RQ5-LOAD](experiments/RQ5/RQ5-LOAD/) contains three series. Each configuration has three repetitions. The two later series repeat only U10 and P200x. Compare the series separately because the runtime, agent and ledger settings changed.

| Series | Deployments | Configuration |
| --- | ---: | --- |
| E9-R1 | 48 | 16 conditions, instrumented agent built from revision `5161f7c6` |
| CPU-V2 | 6 | Revision `809950110`, standard runtime |
| CPU-FIX3 | 6 | Revision `5a1cdd6fe`, standard runtime and dedicated decision ledger |

Join tables by `series`, `configuration` and `repetition`. Pod numbers start at 1 within each deployment.

- **workload_design.csv** records Pod count, per-node capacity, placement (A for one worker, AB for two), rule count, update frequency and target file-open rate.
- **deployment_results.csv** distinguishes confirmations in the 180 s window from those received in the following 10 s. Update counts omit initial authorizations.
- **policy_updates.csv** gives one row per accepted update. All times are offsets in nanoseconds from the start of the measurement window on the issuing host. An activation receipt records when the issuer observed the applied status. A blank receipt leaves activation unconfirmed. Signed reports are periodic and may cover only some versions.
- **pod_activity.csv** gives per-Pod totals and the number of one-second intervals containing at least one successful open. Compute the refusal fraction as total EPERM divided by total attempted opens. Missed slots do not enter that denominator.
- **performance_summary.csv** gives CPU, memory, kernel counters and report checks. The counter residual is generated minus emitted minus dropped. A valid bound report passes verification and matches the workload. A positive report also declares authorized and compliant operation.
- **update_frequency_summary.csv** compares frequencies at 50 Pods, 10 rules and 10,000 offered opens/s. Counts pool three 180 s windows per row. P200x uses 200 Pods and 0.1 updates/s and is reported in the deployment table.

## Measurement conventions

- **RQ1-ACT** reports the interval from policy activation to the kernel's record of application execution on the same worker. The [startup table](experiments/RQ1/RQ1-ACT/starts.csv) covers 80 preparation trials and 55 starts at concurrency 1 or 10. The logs timestamp the agent's reply. They provide no separate timestamp for its receipt by the hook.
- **RQ1-LAT** compares [startup times](experiments/RQ1/RQ1-LAT/starts.csv) for Kubernetes and RuntimeGuard in [15 paired waves](experiments/RQ1/RQ1-LAT/paired-waves.csv). The startup interval runs from the Pod creation request to the first timestamp recorded by the client.
- **[Figure 3](figures/Figure-3.png)** uses the [250 RuntimeGuard starts](experiments/RQ1/RQ1-LAT/activation-to-client.csv) at 50 Pods per wave in RQ1-LAT, series C (24 December 2026). These are the same starts as in the paired comparison. Join the tables by `concurrent_pods`, `paired_wave`, `condition` and `pod_in_wave`.
- **Figure 3 timing.** Both timestamps use the worker's monotonic clock. The interval begins at the end of the first successful policy application after provisional confirmation for the same Pod, cgroup and policy generation. It ends at the client's first monotonic clock reading in `main()`, after the kernel has started the program. For each delay, plot the percentage of the 250 values in `activation_to_client_sample_ms` at or below it. Compute percentiles by linear interpolation at index `(n - 1) * p` in the sorted sample, starting at zero.
- **RQ3-LOAD** records kernel event ring buffer capacity in the `ring_buffer_bytes` column of [trials.csv](experiments/RQ3/RQ3-LOAD/trials.csv). All 30 trials used 1,048,576 bytes (1 MiB).
- **RQ4-WINDOW** compares integer Unix seconds and accepts an age of 15 inclusive. Rejection starts at the recorded synchronization second plus 16. **RQ4-REPLAY** lists qualitative checks.
- **RQ5-SCALE** averages deployment means with equal weights. Initial means use observed Ready times. The additional series marks the deployments used for the published mean. Memory columns refer to the operator and agent.
- **RQ5-CONC** uses linear interpolation at index `(n − 1) × p` over sorted observations, starting at index zero. **RQ5-NET** and the network part of **RQ5-LSM** measure calls to a closed local TCP port.
- **RQ6-ATTEST** summarizes the H100 policy for scenario 03 in [policy_details.csv](experiments/RQ6/RQ6-ATTEST/policy_details.csv). All six [snapshots](experiments/RQ6/RQ6-CHAIN/policy-snapshots.csv) refer to generation 2. Sum `rule_count` by `rule_type` to reproduce the active counts in [startup.csv](experiments/RQ6/RQ6-ATTEST/startup.csv). The 206 file rules cover 201 ordinary paths and five GPU device paths. Only device and network rules list individual targets.
- **RQ6-CHAIN** and **RQ6-VIOL** use a two-second reporting period. RQ6-VIOL provides the signed message digests, public verification keys and signatures for each sequence.

To verify file integrity, run `sha256sum -c SHA256SUMS` from the extracted dataset directory.
