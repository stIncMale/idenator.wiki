You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

<sub>Throughput test name (1), units</sub> \ <sup>Number of threads, synchronized mode (2)</sup> | 1, +BL / -BL | 4, +BL / -BL | 32, +BL / -BL
--- | --- | --- | ---
concurrentNoSleepBigLo, ops/μs| 112.4 | 50.9 | 51.9
concurrentNoSleepSmallLo, ops/μs | 112.4 | 38.2 | 35.0
concurrentSleepBigLo, ops/μs | 48.1 | 30.5 | 31.6
concurrentSleepSmallLo, ops/μs | 0.8 | 0.7 | 0.8
synchronizedNoSleepBigLo, ops/μs | 51.9 | 23.0 | 23.6
synchronizedNoSleepSmallLo, ops/μs | 191.5 | 22.0 | 23.2
synchronizedSleepBigLo, ops/μs | 35.3 | 17.2 | 18.2
synchronizedSleepSmallLo, ops/μs | 0.9 | 0.7 | 0.8

<sub>Latency test name (1), units</sub> \ <sup>Number of threads, synchronized mode (2)</sup> | 1, +BL / -BL | 4, +BL / -BL | 32, +BL / -BL
--- | --- | --- | ---
concurrentNoSleepBigLo, ns/op | 112.4 | 50.9 | -
concurrentNoSleepSmallLo, ns/op | 112.4 | 38.2 | -
concurrentSleepBigLo, ns/op | 48.1 | 30.5 | -
concurrentSleepSmallLo, ns/op | 0.8 | 0.7 | -
synchronizedNoSleepBigLo, ns/op | 51.9 | 23.0 | -
synchronizedNoSleepSmallLo, ns/op | 191.5 | 22.0 | -
synchronizedSleepBigLo, ns/op | 35.3 | 17.2 | -
synchronizedSleepSmallLo, ns/op | 0.9 | 0.7 | -

<sup>(2)</sup> +BL is `-XX:+UseBiasedLocking`, -BL is `-XX:-UseBiasedLocking`