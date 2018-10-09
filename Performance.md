You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

# Test environment
| JDK | OS | Number of processors |
| --- | --- | --- |
| OpenJDK 11+28 | macOS 10.13.6 x86_64 | 4 |

# Baseline
| <sub>Test, MM ops/s</sub> \ <sup>Threads</sup> | 1 | 4 | 32 |
| --- | --- | --- | --- |
| synchronizedIncrement `-XX:-UseBiasedLocking` | 55 | 18 | 18 |
| synchronizedIncrement | 237 | 20 | 21 |
| reentrantRWLockIncrement | 58 | 32 | 31 |
| stampedLockIncrement | 61 | 43 | 42 |
| atomicIncrement | 145 | 51 | 51 |

# Implementations
## [`AbstractHiLoLongIdGenerator`](https://stincmale.github.io/idenator/apidocs/current/stincmale.idenator/stincmale/idenator/AbstractHiLoLongIdGenerator.html)

| <sub>Test (1), MM ops/s</sub> \ <sup>Threads</sup> | 4 | 32 |
| --- | --- | --- |
optimistic1NoSleepBigLo | 42 | 40 |
optimistic1NoSleepSmallLo | 44 | 50 |
optimistic1SleepBigLo | 30 | 31 |
optimistic1SleepSmallLo | 0.72 | 0.79 |
optimistic2NoSleepBigLo | 41 | 47 |
optimistic2NoSleepSmallLo | 41 | 47 |
optimistic2SleepBigLo | 30 | 30 |
optimistic2SleepSmallLo | 0.72 | 0.69 |
stampedLock1NoSleepBigLo | 51 | 52 |
stampedLock1NoSleepSmallLo | 41 | 43 |
stampedLock1SleepBigLo | 26 | 31 |
stampedLock1SleepSmallLo | 0.70 | 1.42 ± 1.19 highly unstable |
stampedLock2NoSleepBigLo | 36 | 42 |
stampedLock2NoSleepSmallLo | 35 | 43 |
stampedLock2SleepBigLo | 26 | 26 |
stampedLock2SleepSmallLo | 0.71 | 0.71 |
synchronized1NoSleepBigLo | 22 | 23 |
synchronized1NoSleepSmallLo | 22 | 23 |
synchronized1SleepBigLo | 15 | 17 |
synchronized1SleepSmallLo | 0.71 | 0.70 |
synchronized2NoSleepBigLo | 23 | 23 |
synchronized2NoSleepSmallLo | 23 | 23 |
synchronized2SleepBigLo | 18 | 17 |
synchronized2SleepSmallLo | 0.71 | 0.71 |

<sup>(1)</sup> bigLo = 1000_000, smallLo = 10_000; delay while generating a new _hi_ value is 10 ± 2 ms.