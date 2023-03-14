# linking

This wiki page is dedicated to all the developers who prefer not to re-invent the wheel. You are our people.

Nextflow has the capacity to link workflows to workflows to workflows to modules. It's a beautiful thing and more information is available on this concept in the [nextflow documentation](https://www.nextflow.io/docs/edge/dsl2.html#module-inclusion).

Not all nextflow workflows can be linked together, however, mostly due to essential scripts in 'bin'. There has been an effort made to make Donut Falls "linkable", mainly because WE wanted to link this workflow to another workflow.

Donut Falls requires the following channels as input:
