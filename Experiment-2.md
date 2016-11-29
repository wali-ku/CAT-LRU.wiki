## Setup
The setup for this experiment is similar to experiment-1. The only difference is: Instead of migrating the starting the intensive application first and migrating it, in this experiment, mild application is first started and later migrated to the second partition when intensive application is started in first partition.

It is expected that in contrast to experiment-1, in this experiment, application migration won't have any effect on the performance of either of the application since:
- Intensive application, upon starting, will fill the partition entirely with its own data because its entries will always be MRU; thus evicting all data belonging to mild-application from this partition
- Killing of mild-application won't have any impact on the performance of intensive application since both are running exclusively in their own partitions.

## Outcome
The following graph is obtained for IPC:
![IPC](https://github.com/Skidro/CAT-LRU/blob/exp_swap/data/ipc_swap.jpg)

And this is the graph for LLC misses:
![IPC](https://github.com/Skidro/CAT-LRU/blob/exp_swap/data/miss_swap.jpg)

Here is a timeline of the events happening in this figure:

| Time Instance | Event | Description |
| :--- | :--- | :--- |
| 0 | Monitoring is started | Intel PQOS library starts measuring hardware LLC events |
| 4 | Mild Application is started | The IPC of Mild Application goes up and reaches its steady state value |
| 24 | Mild Application is migrated to partition-2 and Intensive Application is started | The IPC of Intensive Application goes up and reaches its steady state value. There is no change in the IPC of Mild Application |
| 44 | Mild Application is killed | There is no change in the msises or IPC of Intensive Application |
| 64 | Intensive Application is killed | IPC of partition-2 goes to initial value. System is back to initial state |

## Corollary
The result of this experiment matches with the expectation.