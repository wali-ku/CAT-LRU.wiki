## Setup
In order to verify the first conjuncture, the following experiment is devised:

- Create two mutually exclusive cache partitions in the system via CAT
- Affine a cache aggressive thread to partition-1 and let it run for some time until it has fully filled the partition with its working set
- Migrate the cache aggressive thread to partition-2 and allow it continue its execution
- Run a new thread in partition-1 which has relatively mild cache access pattern
- Monitor the utilization of cache partition-1 by the second application and its performance
- Kill the first application
- Monitor any changes in the utilization of cache partition-1 by the second application and its performance

The script used for conducting this experiment can be seen [here](https://github.com/Skidro/CAT-LRU/blob/master/src/exp_1.sh).

### Modeling Cache Aggressiveness
Both the applications used in this experiment are instances of *bandwidth* benchmark. The difference in the less aggressive application is the fact that after reading a memory address, this instance of bandwidth conducts some computation on it before making the next request. This can be seen more clearly in the code below:

```c
int64_t bench_read()
{
	int i;	
	int64_t sum = 0;
	uint32_t load_factor = UINT_MAX;
	uint32_t delay = load_factor;

	for ( i = 0; i < g_mem_size/4; i+=(CACHE_LINE_SIZE/4) ) {
		sum += g_mem_ptr[i];

		/* Perform useless cpu intensive operation to delay the
		   next memory access */
		while (delay)
			delay /= 2;

		/* Reset the delay factor for next iteration */
		delay = load_factor;
		
	}

	g_nread += g_mem_size;
	return sum;
}
```

## Outcome
The following graph is obtained for IPC:
![IPC](https://github.com/Skidro/CAT-LRU/blob/exp_swap/data/ipc.jpg)

And this is the graph for LLC misses:
![IPC](https://github.com/Skidro/CAT-LRU/blob/exp_swap/data/miss.jpg)

Here is a timeline of the events happening in this figure:

| Time Instance | Event | Description |
| :--- | :--- | :--- |
| 0 | Monitoring is started | Intel PQOS library starts measuring hardware LLC events |
| 4 | Intensive Application is started | The IPC of Intensive Application goes up and reaches its steady state value |
| 24 | Intensive Application is migrated to partition-2 and Mild Application is started | The IPC of Mild Application goes up and reaches its steady state value. Notice that the IPC of Intensive Application which is now running in partition-2 goes further up. The miss-graph shows that Mild Application experiences a large number of cache misses in this interval |
| 44 | Intensive Application is killed | IPC of partition-1 drops to initial value. The number of misses experienced by Mild Application go significantly down and its IPC improves |
| 64 | Mild Application is killed | IPC of partition-2 goes to initial value. System is back to initial state |

## Corollary
From the above results, it is confirmed that the hypothesis being tested in this experiment is indeed true. This is evident from the third and fourth step in the above event list. When the Intensive Application is migrated to its other partition, its miss-rate drops to zero indicating that in addition to its new partition for servicing misses, it is still using its old partition for servicing hits. On the other hand, the second (mild) application experiences significant number of misses in this duration even though its working set size is small enough to fit inside its cache partition. This can only be due to the fact that the Mild Application is unable to utilize its allocated partition to the fullest due to the presence of Intensive Application. This observation is further confirmed in step-4 when the number of misses experienced by Mild Application go down once the Intensive Application exits.