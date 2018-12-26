You can run the performance tests yourself, see [Contributor Guide](https://github.com/stIncMale/idenator/blob/master/contributing.md) for details.

## Test environment
| JDK | OS | Number of processors |
| --- | --- | --- |
| OpenJDK 11+28 (build by Oracle from https://jdk.java.net/11/) | macOS 10.13.6 x86_64 | 4 |

## Baseline ([`long` counter increment throughput](https://github.com/stIncMale/idenator/blob/master/performance-tests/src/test/java/stincmale/idenator/performance/BaselinePerformanceTest.java))
| <sub>Test, MM ops/s</sub> \ <sup>Threads</sup> | 1 | 4 | 32 |
| --- | --- | --- | --- |
| synchronizedIncrement `-XX:-UseBiasedLocking` | 55 | 18 | 18 |
| synchronizedIncrement | 242 | 20 | 20 |
| reentrantRWLockIncrement | 57 | 35 | 35 |
| stampedLockIncrement | 60 | 42 | 45 |
| atomicIncrement | 144 | 51 | 52 |

## [`ConcurrentTwoPhaseLongIdGenerator.next`](https://github.com/stIncMale/idenator/blob/master/performance-tests/src/test/java/stincmale/idenator/performance/LongIdGeneratorPerformanceTest.java)
| <sub>Test (1), MM ops/s</sub> \ <sup>Threads</sup> | 1 | 4 | 32 |
| --- | --- | --- | --- |
smallLo | 110 | 43 | 44 |
bigLo | 110 | 43 | 44 |
smallLoSleep | 0.86 | 0.85 | 0.85 |
bigLoSleep | 49 | 31 | 31 |

<sup>(1)</sup> smallLo = 10_000, bigLo = 1000_000; sleep while generating a new `hi` value is about [9-10ms](https://github.com/stIncMale/idenator/blob/master/performance-tests/src/test/java/stincmale/idenator/performance/EphemeralStrictlyIncreasingHiGeneratorPerformanceTest.java) and represents a time interval required for generating it.