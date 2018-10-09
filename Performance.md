You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

# Test environment
| JDK | OS | Number of processors |
| --- | --- | --- |
| OpenJDK 11+28 | macOS 10.13.6 x86_64 | 4 |

# Baseline
| <sub>Test</sub> \ <sup>Threads, options (1)</sup> | 1, `+` / `-` | 4, `+` / `-` | 32, `+` / `-` |
| --- | --- | --- | --- |
| atomicIncrement, MM ops/s | 144.598 ± 0.092 / 142.851 ± 0.133 | 50.951 ± 0.102 / 50.731 ± 0.152 | 51.450 ± 0.362 / 51.565 ± 0.531 |
| reentrantRWLockIncrement, MM ops/s | 57.730 ± 0.135 / 56.996 ± 0.167 | 31.564 ± 1.192 / 30.005 ± 0.735 | 30.996 ± 1.320 / 29.241 ± 0.975 |
| stampedLockIncrement, MM ops/s | 60.644 ± 0.031 / 59.949 ± 0.051 | 42.525 ± 2.864 / 45.727 ± 1.053 | 41.855 ± 2.734 / 43.148 ± 2.877 |
| synchronizedIncrement, MM ops/s | 237.312 ± 5.474 / 54.542 ± 0.157 | 20.369 ± 0.046 / 18.035 ± 0.111 | 20.679 ± 0.144 / 18.200 ± 0.078 |

# Implementations
## [`AbstractHiLoLongIdGenerator`](https://stincmale.github.io/idenator/apidocs/current/stincmale.idenator/stincmale/idenator/AbstractHiLoLongIdGenerator.html)

| <sub>Test (2)</sub> \ <sup>Threads, options</sup> | 1, `+` / `-` | 4, `+` / `-` | 32, `+` / `-` |
| --- | --- | --- | --- |
| concurrentNoSleepBigLo, MM ops/s |  /  |  /  |  /  |
| concurrentNoSleepSmallLo, MM ops/s |  /  |  /  |  /  |
| concurrentSleepBigLo, MM ops/s |  /  |  /  |  /  |
| concurrentSleepSmallLo, MM ops/s |  /  |  /  |  /  |
| synchronizedNoSleepBigLo, MM ops/s |  /  |  /  |  /  |
| synchronizedNoSleepSmallLo, MM ops/s |  /  |  /  |  /  |
| synchronizedSleepBigLo, MM ops/s |  /  |  /  |  /  |
| synchronizedSleepSmallLo, MM ops/s |  /  |  /  |  /  |

***

<sup>(1)</sup> `+` is `-XX:+UseBiasedLocking`, `-` is `-XX:-UseBiasedLocking

<sup>(2)</sup> bigLo = 1000_000, smallLo = 10_000