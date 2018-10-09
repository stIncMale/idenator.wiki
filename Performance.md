You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

# Test environment
| JDK | OS | Number of processors |
| --- | --- | --- |
| OpenJDK 11+28 | macOS 10.13.6 x86_64 | 4 |

# Baseline
| <sub>Test name</sub> \ <sup>Number of threads (2)</sup> | 1, `+` / `-` | 4, `+` / `-` | 32, `+` / `-` |
| --- | --- | --- | --- |
| atomicIncrement, MM ops/s | 144.598 ± 0.092 / 142.851 ± 0.133 | 50.951 ± 0.102 / 50.731 ± 0.152 | 51.450 ± 0.362 / 51.565 ± 0.531 |
| reentrantRWLockIncrement, MM ops/s | 57.730 ± 0.135 / 56.996 ± 0.167 | 31.564 ± 1.192 / 30.005 ± 0.735 | 30.996 ± 1.320 / 29.241 ± 0.975 |
| stampedLockIncrement, MM ops/s | 60.644 ± 0.031 / 59.949 ± 0.051 | 42.525 ± 2.864 / 45.727 ± 1.053 | 41.855 ± 2.734 / 43.148 ± 2.877 |
| synchronizedIncrement, MM ops/s | 237.312 ± 5.474 / 54.542 ± 0.157 | 20.369 ± 0.046 / 18.035 ± 0.111 | 20.679 ± 0.144 / 18.200 ± 0.078 |




<sub>Test name (1)</sub> \ <sup>Number of threads (2)</sup> | 1, `+` / `-` | 4, `+` / `-` | 32, `+` / `-`
--- | --- | --- | ---
concurrentNoSleepBigLo, ops/μs| 112.4 | 50.9 | 51.9
concurrentNoSleepSmallLo, ops/μs | 112.4 | 38.2 | 35.0
concurrentSleepBigLo, ops/μs | 48.1 | 30.5 | 31.6
concurrentSleepSmallLo, ops/μs | 0.8 | 0.7 | 0.8
synchronizedNoSleepBigLo, ops/μs | 51.9 | 23.0 | 23.6
synchronizedNoSleepSmallLo, ops/μs | 191.5 | 22.0 | 23.2
synchronizedSleepBigLo, ops/μs | 35.3 | 17.2 | 18.2
synchronizedSleepSmallLo, ops/μs | 0.9 | 0.7 | 0.8

<sub>Test name (1)</sub> \ <sup>Number of threads (2)</sup> | 1, `+` / `-` | 4, `+` / `-` | 32, `+` / `-`
--- | --- | --- | ---
concurrentNoSleepBigLo, ns/op | 112.4 | 50.9 | -
concurrentNoSleepSmallLo, ns/op | 112.4 | 38.2 | -
concurrentSleepBigLo, ns/op | 48.1 | 30.5 | -
concurrentSleepSmallLo, ns/op | 0.8 | 0.7 | -
synchronizedNoSleepBigLo, ns/op | 51.9 | 23.0 | -
synchronizedNoSleepSmallLo, ns/op | 191.5 | 22.0 | -
synchronizedSleepBigLo, ns/op | 35.3 | 17.2 | -
synchronizedSleepSmallLo, ns/op | 0.9 | 0.7 | -

<sup>(1)</sup> bigLo = 1000_000, smallLo = 10_000

<sup>(2)</sup> `+` is `-XX:+UseBiasedLocking`, `-` is `-XX:-UseBiasedLocking`