# CAT-LRU
This repository contains source code, execution scripts and data collected from experiments aimed at analyzing the impact of pseudo-LRU cache replacement policy on CAT partitioning.

## Hypothesis
In the RTAS-2016 paper **vCAT: Dynamic Cache Management using CAT Virtualization**, it is conjuctured that:
> It seems reasonable at first to allow a task A to access (via cache hits) cache lines in its old partitions, which are now owned by another task B. The intuition is that, if B experiences cache misses, CAT would allocate these cache lines to B; subsequently, A would experience cache misses when it attempts to access the same cache lines, and CAT would then allocate cache lines for A in its currently assigned partitions. Unfortunately, this does not always hold: for certain cache replacement policies, such as pseudo-LRU on the Intel cache, it is possible that, if A keeps aggressively accessing its content, the content will remain in the old partitions and prevent B from gaining full control over these partitions.

If the above hypothesis is indeed true (which seems reasonable), it can be a significant source of cache performance deterioration for certain co-running workload mixes. The aim of the experiment at hand is to do the following:

- Verify if the above conjucture holds true for the Intel Haswell E5-2618L v3 Platform which has CAT and pseudo-LRU
- Identify the extent to which the performance of an application can get deteriorated because of this effect

## Experiments
The experiments conducted to verify the hypothesis stated above can be seen [here](![IPC](https://github.com/Skidro/CAT-LRU/blob/master/data/ipc.jpg)).