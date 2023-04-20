# test subworkflow

Tests are annoying to develop, but really useful once they have been. As such, the are a couple of options for testing.

```mermaid
---
Donut Falls
---
flowchart LR

A[Downloads fastq file] --> B[Runs through Donut Falls]
```

Most of the tests use the `subset15000.fq.gz` from nf-core's [test-datasets](https://github.com/nf-core/test-datasets) repository. Trycycler uses the [Great Dataset](https://github.com/rrwick/Trycycler/wiki/Demo-datasets) from Trycycler's wiki

Relevant parameters (params) and their default values
```
# set 'params.test_wf = true' to run tests
params.test_wf = false
```