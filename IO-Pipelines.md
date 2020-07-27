This page describes how input and output is handled by containers.

## External Pipelines

External pipelines are for the containers to interact with the outside world (Amazon SQS).

[Input pipeline](https://github.com/team-stack-underflow/containers/blob/master/dockerfiles/context/input.py)
[Output pipeline](https://github.com/team-stack-underflow/containers/blob/master/dockerfiles/context/output.py)

## Internal Pipelines

Data is piped from the external pipelines into the executable.

Output from the executable is collected and piped into the external pipeline. Both standard output and standard error streams are merged.

[REPL Example](https://github.com/team-stack-underflow/containers/blob/ccab1d5c6153628604722631eb609e7e1e3dedfd/dockerfiles/python/repl#L2)
[Compile Example](https://github.com/team-stack-underflow/containers/blob/ccab1d5c6153628604722631eb609e7e1e3dedfd/dockerfiles/javascript/compile#L5)

## Compile-specific Pipelines

Compile mode images have 1-2 additional scripts to run.

[Download pipeline](https://github.com/team-stack-underflow/containers/blob/master/dockerfiles/context/download.py)
[Compile pipeline](https://github.com/team-stack-underflow/containers/blob/master/dockerfiles/context/compile.py)

The download script is for the container to retrieve the program to compile and execute.

The compile script is for languages that require an additional step to compile the program. If there are compilation errors in this step, they will be sent back to the client as output.

