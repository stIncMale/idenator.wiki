You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

# Test environment
| JDK | OS | Number of processors |
| --- | --- | --- |
| OpenJDK 11+28 | macOS 10.13.6 x86_64 | 4 |

# Baseline
| <sub>Test</sub> \ <sup>Threads</sup> | 1 | 4 | 32 |
| --- | --- | --- | --- |
| synchronizedIncrement `-XX:-UseBiasedLocking`, MM ops/s | 55 | 18 | 18 |
| synchronizedIncrement, MM ops/s | 237 | 20 | 21 |
| reentrantRWLockIncrement, MM ops/s | 58 | 32 | 31 |
| stampedLockIncrement, MM ops/s | 61 | 43 | 42 |
| atomicIncrement, MM ops/s | 145 | 51 | 51 |

# Implementations
## [`AbstractHiLoLongIdGenerator`](https://stincmale.github.io/idenator/apidocs/current/stincmale.idenator/stincmale/idenator/AbstractHiLoLongIdGenerator.html)

| <sub>Test (1)</sub> \ <sup>Threads</sup> | 4 | 32 |
| --- | --- | --- |
optimistic1NoSleepBigLo, MM ops/s | 42.931 ± 4.648 | 40.754 ± 3.630 |
optimistic1NoSleepSmallLo, MM ops/s | 42.740 ± 4.679 | 44.078 ± 4.007 |
optimistic1SleepBigLo, MM ops/s | 29.812 ± 0.441 | 30.557 ± 1.346 |
optimistic1SleepSmallLo, MM ops/s | 0.699 ± 0.012 | 0.762 ± 0.012 |
optimistic2NoSleepBigLo, MM ops/s | 47.075 ± 4.051 | 40.380 ± 3.893 |
optimistic2NoSleepSmallLo, MM ops/s | 42.670 ± 4.751 | 39.056 ± 4.367 |
optimistic2SleepBigLo, MM ops/s | 29.936 ± 0.374 | 30.982 ± 1.302 |
optimistic2SleepSmallLo, MM ops/s | 0.697 ± 0.012 | 0.741 ± 0.020 |
stampedLock1NoSleepBigLo, MM ops/s | 50.601 ± 0.266 | 51.130 ± 0.648 |
stampedLock1NoSleepSmallLo, MM ops/s | 38.114 ± 4.147 | 46.473 ± 3.965 |
stampedLock1SleepBigLo, MM ops/s | 24.856 ± 1.492 | 34.871 ± 9.246 |
stampedLock1SleepSmallLo, MM ops/s | 0.683 ± 0.014 | 0.691 ± 0.023 |
stampedLock2NoSleepBigLo, MM ops/s | 50.854 ± 0.112 | 47.349 ± 4.067 |
stampedLock2NoSleepSmallLo, MM ops/s | 42.460 ± 4.811 | 48.208 ± 4.896 |
stampedLock2SleepBigLo, MM ops/s | 26.453 ± 1.763 | 24.106 ± 1.759 |
stampedLock2SleepSmallLo, MM ops/s | 0.675 ± 0.011 | 0.664 ± 0.021 |
synchronized1NoSleepBigLo, MM ops/s | 21.186 ± 0.611 | 22.639 ± 0.153 |
synchronized1NoSleepSmallLo, MM ops/s | 21.866 ± 0.217 | 22.323 ± 0.128 |
synchronized1SleepBigLo, MM ops/s | 16.524 ± 0.236 | 17.160 ± 0.242 |
synchronized1SleepSmallLo, MM ops/s | 0.682 ± 0.011 | 0.689 ± 0.011 |
synchronized2NoSleepBigLo, MM ops/s | 22.828 ± 0.174 | 22.886 ± 0.269 |
synchronized2NoSleepSmallLo, MM ops/s | 22.492 ± 0.109 | 22.965 ± 0.180 |
synchronized2SleepBigLo, MM ops/s | 16.374 ± 0.552 | 17.320 ± 0.314 |
synchronized2SleepSmallLo, MM ops/s | 0.676 ± 0.010 | 0.687 ± 0.014 |

***

<sup>(1)</sup> bigLo = 1000_000, smallLo = 10_000