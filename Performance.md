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
optimistic1NoSleepBigLo, MM ops/s |  /  |  /  | 40.754 ± 3.630 / 40.295 ± 4.011 |
optimistic1NoSleepSmallLo, MM ops/s |  /  |  /  | 44.078 ± 4.007 / 43.268 ± 4.445 |
optimistic1SleepBigLo, MM ops/s |  /  |  /  | 30.557 ± 1.346 / 31.806 ± 1.420 |
optimistic1SleepSmallLo, MM ops/s |  /  |  /  | 0.762 ± 0.012 / 0.797 ± 0.016 |
optimistic2NoSleepBigLo, MM ops/s |  /  |  /  | 40.380 ± 3.893 / 43.101 ± 4.874 |
optimistic2NoSleepSmallLo, MM ops/s |  /  |  /  | 39.056 ± 4.367 / 47.122 ± 4.102 |
optimistic2SleepBigLo, MM ops/s |  /  |  /  | 30.982 ± 1.302 / 31.158 ± 1.418 |
optimistic2SleepSmallLo, MM ops/s |  /  |  /  | 0.741 ± 0.020 / 0.741 ± 0.032 |
stampedLock1NoSleepBigLo, MM ops/s |  /  |  /  | 51.130 ± 0.648 / 51.770 ± 0.631 |
stampedLock1NoSleepSmallLo, MM ops/s |  /  |  /  | 46.473 ± 3.965 / 38.584 ± 3.807 |
stampedLock1SleepBigLo, MM ops/s |  /  |  /  | 34.871 ± 9.246 / 33.648 ± 6.893 |
stampedLock1SleepSmallLo, MM ops/s |  /  |  /  | 0.691 ± 0.023 / 0.711 ± 0.017 |
stampedLock2NoSleepBigLo, MM ops/s |  /  |  /  | 47.349 ± 4.067 / 34.611 ± 0.536 |
stampedLock2NoSleepSmallLo, MM ops/s |  /  |  /  | 48.208 ± 4.896 / 43.474 ± 4.829 |
stampedLock2SleepBigLo, MM ops/s |  /  |  /  | 24.106 ± 1.759 / 26.655 ± 2.471 |
stampedLock2SleepSmallLo, MM ops/s |  /  |  /  | 0.664 ± 0.021 / 0.730 ± 0.016 |
synchronized1NoSleepBigLo, MM ops/s |  /  |  /  | 22.639 ± 0.153 / 23.944 ± 0.152 |
synchronized1NoSleepSmallLo, MM ops/s |  /  |  /  | 22.323 ± 0.128 / 23.010 ± 0.244 |
synchronized1SleepBigLo, MM ops/s |  /  |  /  | 17.160 ± 0.242 / 17.972 ± 0.321 |
synchronized1SleepSmallLo, MM ops/s |  /  |  /  | 0.689 ± 0.011 / 0.721 ± 0.019 |
synchronized2NoSleepBigLo, MM ops/s |  /  |  /  | 22.886 ± 0.269 / 22.975 ± 0.207 |
synchronized2NoSleepSmallLo, MM ops/s |  /  |  /  | 22.965 ± 0.180 / 22.433 ± 0.532 |
synchronized2SleepBigLo, MM ops/s |  /  |  /  | 17.320 ± 0.314 / 17.463 ± 0.248 |
synchronized2SleepSmallLo, MM ops/s |  /  |  /  | 0.687 ± 0.014 / 0.707 ± 0.014 |

***

<sup>(1)</sup> `+` is `-XX:+UseBiasedLocking`, `-` is `-XX:-UseBiasedLocking

<sup>(2)</sup> bigLo = 1000_000, smallLo = 10_000