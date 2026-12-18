# Roadmap

dokimi is built in milestones. Each one delivers something usable, and nothing is built before
the design it depends on is settled. **Milestone-01 becomes the first release, 0.1.**

## Milestone-01: the first end-to-end run

<span class="dk-status dk-status--works">released as 0.1</span>

A deliberately narrow first slice. One cluster, one `iperf2` test, UDP or TCP, between two nodes
you name, over the pod network, measured through a managed Prometheus, evaluated against
throughput and packet-loss criteria, results written as CSV and JSONL, and everything the run
created cleaned up afterwards.

| Work item | State |
| --- | --- |
| Repository, toolchain and continuous integration | <span class="dk-status dk-status--works">done</span> |
| Orchestrator container image and release wiring | <span class="dk-status dk-status--works">done</span> |
| Test definitions in YAML and Robot | <span class="dk-status dk-status--works">done</span> |
| CLI: validate, dry-run, submit, stream, reattach | <span class="dk-status dk-status--works">done</span> |
| Cluster discovery, node resolution and planning | <span class="dk-status dk-status--works">done</span> |
| A multi-node test environment on one machine | <span class="dk-status dk-status--works">done</span> |
| Rename to dokimi | <span class="dk-status dk-status--works">done</span> |
| Run identity, ownership labels, one run at a time per cluster | <span class="dk-status dk-status--works">done</span> |
| Preflight: check the cluster before running | <span class="dk-status dk-status--works">done</span> |
| Managed Prometheus, with a node-exporter when the cluster has none | <span class="dk-status dk-status--works">done</span> |
| The `iperf2` test type: its plugin, its image and the per-test readiness gate | <span class="dk-status dk-status--works">done</span> |
| Choosing every image a run uses when you submit | <span class="dk-status dk-status--works">done</span> |
| The `iperf2` exporter | <span class="dk-status dk-status--works">done</span> |
| Running the test through Robot Framework, with Robot's report | <span class="dk-status dk-status--works">done</span> |
| Bringing Robot's report back to your machine | <span class="dk-status dk-status--works">done</span> |
| Measurement | <span class="dk-status dk-status--works">done</span> |
| Evaluating the pass criteria | <span class="dk-status dk-status--works">done</span> |
| Result files: CSV and JSONL, and `dokimi prometheus` | <span class="dk-status dk-status--works">done</span> |
| Post-run diagnostics | <span class="dk-status dk-status--works">done</span> |
| Outcomes, cleanup and the final exit code | <span class="dk-status dk-status--works">done</span> |
| An end-to-end acceptance run | <span class="dk-status dk-status--works">done</span> |
| Shell completion for bash, zsh and fish | <span class="dk-status dk-status--works">done</span> |

## Milestone-02: whole-cluster test matrices

<span class="dk-status dk-status--planned">planned</span>

From one pair of nodes to a test across a whole cluster. You write a test once, *all-to-all*,
and dokimi works out every pair of nodes. Pairs run one after another by default, or in parallel
as an option. Test definitions get a versioned schema. One-to-many matrices, topology labels such as
zones, and [criteria for part of a matrix](https://github.com/dokimi-io/dokimi/issues/111) come
after this milestone.

The work items, in the order they can start. Items in the same step can be built at the same
time. "Needs" says what each one waits for, and the graph below shows the same.

| Step | Work item | Needs |
| --- | --- | --- |
| 1 | [Versioned test definition schema in both formats](https://github.com/dokimi-io/dokimi/issues/94) | — |
| 1 | [Configuration precedence and the effective configuration](https://github.com/dokimi-io/dokimi/issues/99) | — |
| 1 | [Diagnostics: what a run found, added and left](https://github.com/dokimi-io/dokimi/issues/104) | — |
| 2 | [Test-type parameters in the document, warm-up first](https://github.com/dokimi-io/dokimi/issues/95) | the schema |
| 2 | [Matrix in the test definition](https://github.com/dokimi-io/dokimi/issues/96) | the schema |
| 3 | [Node selection and matrix expansion](https://github.com/dokimi-io/dokimi/issues/97) | the matrix fields |
| 3 | [Checking criteria before deploying](https://github.com/dokimi-io/dokimi/issues/105) | test-type parameters |
| 4 | [Run many pairs and merge their results](https://github.com/dokimi-io/dokimi/issues/100) | the matrix expansion |
| 4 | [The Job's deadline from the matrix](https://github.com/dokimi-io/dokimi/issues/101) | the matrix expansion |
| 5 | [Inspect a matrix before deploying it](https://github.com/dokimi-io/dokimi/issues/98) | expansion, configuration, deadline |
| 5 | [Parallel waves](https://github.com/dokimi-io/dokimi/issues/102) | running many pairs |
| 5 | [`retry` and `optional`](https://github.com/dokimi-io/dokimi/issues/103) | the schema, running many pairs |
| 6 | [Acceptance run: all-to-all](https://github.com/dokimi-io/dokimi/issues/106) | everything in steps 3 to 5, and the diagnostics |

Plus smaller fixes and improvements: see [the milestone](https://github.com/dokimi-io/dokimi/milestone/2).

```mermaid
flowchart LR
    S94["Versioned schema"] --> S95["Test-type parameters"]
    S94 --> S96["Matrix fields"]
    S94 --> S103["retry and optional"]
    S96 --> S97["Matrix expansion"]
    S95 --> S105["Check criteria<br/>before deploying"]
    S97 --> S100["Run many pairs"]
    S97 --> S101["Deadline"]
    S97 --> S98["Inspect a matrix"]
    S99["Configuration<br/>precedence"] --> S98
    S101 --> S98
    S100 --> S102["Parallel waves"]
    S100 --> S103
    S98 --> S106["Acceptance run:<br/>all-to-all"]
    S101 --> S106
    S102 --> S106
    S103 --> S106
    S104["Diagnostics"] --> S106
    S105 --> S106
```

One of the longest chains runs from the schema through the matrix fields, the expansion and
running many pairs to the acceptance run. The configuration and the diagnostics can be built alongside it.

## After Milestone-02

<span class="dk-status dk-status--planned">planned</span>

These milestones are planned, not scheduled. Their order can change as each release teaches
us more.

**Milestone-03: more test types.** `iperf3` and IRTT next to `iperf2`, including latency, without
test-type-specific code in the core.

**Milestone-04: results that last.** An optional external result database, repeated runs and
aggregation, historical baselines, and regression detection.

**Milestone-05: stable interfaces.** The interfaces move from their alpha versions to `v1`, with explicit
compatibility guarantees and migration rules, ahead of a Kubernetes Operator.

**Milestone-06: multi-cluster.** Tests between clusters: discovery, connectivity, security and
correlating results from more than one cluster.
