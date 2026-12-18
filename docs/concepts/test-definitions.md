# Test definitions

A test definition says which two nodes to test between, what traffic to send, and which criteria
decide pass or fail. You can write it as a **YAML document** or as a **Robot Framework suite**.
The file suffix decides which: `.yaml`/`.yml` or `.robot`.

The two formats are peers, not a primary format and a fallback. No criterion can be written in
one and not in the other.

## The same test, twice

=== "YAML"

    ```yaml
    apiVersion: dokimi.io/v1alpha2
    kind: NetworkTest

    metadata:
      name: worker-01-to-worker-02-udp
      labels:
        team: netops
      annotations:
        ticket: NET-1234

    spec:
      placement:
        mode: explicit
        source: worker-01
        target: worker-02

      test:
        type: iperf2
        protocol: udp
        duration: 30s
        targetBandwidth: 1G

      monitoring:
        mode: managed

      validation:
        - metric: throughput
          comparison: atLeast
          threshold: 950
          unit: megabits per second
        - metric: packetLoss
          comparison: atMost
          threshold: 0
          unit: percent

      results:
        directory: ./results
    ```

=== "Robot"

    ```robot
    *** Settings ***
    Documentation       worker-01-to-worker-02-udp
    Metadata            apiVersion           dokimi.io/v1alpha2
    Metadata            label:team           netops
    Metadata            annotation:ticket    NET-1234
    Resource            resources/Dokimi.resource

    *** Variables ***
    ${SOURCE_NODE}         worker-01
    ${TARGET_NODE}         worker-02
    ${TEST_TYPE}           iperf2
    ${PROTOCOL}            udp
    ${TEST_DURATION}       30s
    ${TARGET_BANDWIDTH}    1G
    ${MONITORING_MODE}     managed
    ${RESULTS_DIRECTORY}   ./results

    *** Test Cases ***
    worker-01-to-worker-02-udp
        Run Network Test
        ...    type=${TEST_TYPE}
        ...    protocol=${PROTOCOL}
        ...    source=${SOURCE_NODE}
        ...    target=${TARGET_NODE}
        ...    bandwidth=${TARGET_BANDWIDTH}
        ...    duration=${TEST_DURATION}

        Throughput Should Be     At Least    950    megabits per second
        Packet Loss Should Be    At Most     0      percent
    ```

## What a definition contains

| Field | Accepted values |
| --- | --- |
| `apiVersion` | `dokimi.io/v1alpha2`, the version of the format. See [Versions](#versions) |
| `kind` | `NetworkTest` |
| `metadata.name` | the test's name: letters, digits, single spaces and a little punctuation |
| `metadata.labels`, `metadata.annotations` | optional. See [Labels and annotations](#labels-and-annotations) |
| `spec.placement.mode` | `explicit`: you name both nodes |
| `spec.placement.source`, `spec.placement.target` | two **different** Kubernetes node names |
| `spec.test.type` | `iperf2` |
| `spec.test.protocol` | `udp` or `tcp` |
| `spec.test.duration` | a number with `ms`, `s`, `m` or `h`, for example `30s` |
| `spec.test.targetBandwidth` | a number with an optional `K`, `M` or `G`, for example `1G`. The prefixes are **decimal**: `1G` is 10⁹ bits per second |
| `spec.monitoring.mode` | `managed`, `existing` or `auto`. Defaults to `auto`. See [Monitoring modes](#monitoring-modes) |
| `spec.validation` | **at least one** pass criterion. See [Pass criteria](pass-criteria.md) |
| `spec.results.directory` | where the run's reports go on your machine, under the run id. Defaults to `./results` |

These are the values the parser accepts today. Images are not part of a definition: they are
chosen when you submit, so the same test runs unchanged in every cluster.
[Installation](../getting-started/installation.md#the-images-a-run-uses) shows how.

## Versions

`apiVersion` is the version of the definition format, not of dokimi. A new version of the format
comes with a new dokimi release, but most releases bring none, and `dokimi --version` shows both.
In a Robot suite the version is `Metadata    apiVersion    dokimi.io/v1alpha2`.

| Version | |
| --- | --- |
| `dokimi.io/v1alpha2` | The current version, and what dokimi writes |
| `dokimi.io/v1alpha1` | dokimi 0.1's format, with `placement`, `test`, `monitoring`, `validation` and `results` at the top level instead of under `spec`, and no labels or annotations. Still read: a definition in it runs exactly as if written in the current version, and the file stays as it is. `dokimi convert --to yaml` prints it in the current version. A Robot suite without `apiVersion` is read as this version |

A version dokimi doesn't read is refused with exit code `3`, and the message names the versions it
does read. While a version ends in `alpha`, it may still change in a way that breaks a definition,
and when it does, the version changes with it.

## The schema

Each version has a JSON Schema, which is what dokimi checks a YAML definition against:

- [`dokimi.io/v1alpha2`](../schemas/networktest/v1alpha2.json)
- [`dokimi.io/v1alpha1`](../schemas/networktest/v1alpha1.json)

An editor or a CI job can check a definition against it too. With the YAML language server, in
VS Code for example, a first line like this one completes and checks fields as you type:

```yaml
# yaml-language-server: $schema=https://dokimi.io/schemas/networktest/v1alpha2.json
```

## Labels and annotations

`metadata.labels` and `metadata.annotations` say something about the test, such as the team it
belongs to or the ticket it was written for. They change nothing a run does, and are kept with
its results: in the suite as `Metadata    label:<key>` and `Metadata    annotation:<key>`, which
Robot shows in its log and report, in the `labels` and `annotations` columns of the
[result files](runs.md#the-result-files), and in `run.json`. They are not added to the run's
metrics.

Their keys are Kubernetes' qualified names, such as `team` or `example.com/ticket`, and a label's
value is what Kubernetes allows: empty, or at most 63 letters, digits, `-`, `_` and `.`. An
annotation's value is free text, limited to what the suite that runs can carry as written:
letters, digits, single spaces and `-_.:/()+,=?&@!*;'"<>[]~%#|`, starting with a letter or digit.
In YAML, quote a value with a space before a `#`, such as `'see #12'`: unquoted, YAML reads the
rest as a comment.

## Several definitions in one file

A YAML file may hold several definitions, one per document, separated by `---`. `dokimi validate`
checks them all and `dokimi convert` converts them all, and a problem in one names the document
and the line it starts on. A run runs one definition, so `submit` and `preflight` refuse a file
with several, with exit code `3`: give the one to run a file of its own. A Robot suite holds one.

## Monitoring modes

| Mode | What it means | Status |
| --- | --- | --- |
| `managed` | The run starts its own Prometheus, which scrapes the run's exporters, and keeps it after the run | <span class="dk-status dk-status--works">works today</span> |
| `auto` | Use a compatible Prometheus the cluster already has, or fall back to `managed`. Detecting one is not built yet, so today `auto` always falls back to `managed`, and the log says so | <span class="dk-status dk-status--works">falls back to managed today</span> |
| `existing` | Use a Prometheus the cluster already has, and modify nothing else | <span class="dk-status dk-status--planned">planned</span> |

`validate` and `submit` refuse `existing` today, with exit code `3`, so a run that could only
fail is never created. [Runs and exit codes](runs.md#what-a-run-creates) describes what a
`managed` run deploys.

## Strict, on purpose

What eventually runs is never the file you wrote. It is a suite rendered from what dokimi
**parsed**. Anything the parser did not understand would silently not run, and a criterion that
silently does not run is a test that passes without checking anything. So dokimi refuses
instead:

- in YAML, any field [the schema](#the-schema) does not define, and a key written twice, which
  YAML would otherwise resolve by keeping the last one;
- in a Robot suite, anything dokimi would not itself produce: any keyword other than
  `Run Network Test` and the criterion keywords, control structures such as `IF` and `FOR`,
  `[Setup]`, `[Teardown]`, `Suite Teardown`, other imports, a `*** Keywords ***` section, a second
  test case, or a variable it does not know.

Every refusal says where and why. In YAML that is the field's path, with every problem at once:

```text
dokimi: 2 problems:
  - spec.test is missing required field(s) 'duration'
  - unknown field(s) in spec.test: 'duraton'. Accepted fields are: 'duration', 'protocol', 'targetBandwidth', 'type'
```

dokimi reads a YAML file as YAML 1.2 does, as an editor's YAML language server does too. Only
`true` and `false` are booleans, so `on`, `off`, `yes` and `no` stay text, and `1:30` stays text
rather than becoming a number. A key must be text: one that isn't, such as `123`, is refused with
its line, and quoting it, as `'123'`, makes it text.

In a Robot suite it is the line:

```text
dokimi: line 26: unrecognised keyword 'Packet Loss Shuld Be'. A test case may
call only 'Run Network Test' and the criterion keywords, because anything else would not
be carried into the suite that runs.
```

Keyword names are matched the way Robot matches them, so `packet loss should be` and
`Packet_Loss_Should_Be` both read as `Packet Loss Should Be`.

A malformed definition exits `3`, before anything is created.
