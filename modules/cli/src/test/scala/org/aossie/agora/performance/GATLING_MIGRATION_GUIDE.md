# Scalameter to Gatling Migration Guide

## Overview

This guide maps Scalameter concepts to Gatling equivalents for migrating performance tests from Scalameter to Gatling. Gatling provides full support for Scala 2.13 and Scala 3, making it a suitable replacement for Scalameter.

## Conceptual Mapping

### Core Concepts

| Scalameter | Gatling Equivalent | Description |
|------------|-------------------|-------------|
| `Bench.ForkedTime` | `Simulation` with `setUp` | Main test execution container |
| `Measurer` | Gatling's built-in metrics | Automatic measurement of response times |
| `Executor` | `inject` methods (rampUsers, constantUsersPerSec, etc.) | Controls how users/requests are injected |
| `Aggregator` | Gatling assertions and statistics | Aggregates and reports performance metrics |
| `Benchmark` | `Scenario` | Defines a sequence of operations to test |
| `Gen` (data generation) | Gatling `feed` or custom data builders | Generates test data |
| `config` | `setUp` with `protocols` and `assertions` | Test configuration |

### Detailed Mappings

#### 1. Test Structure

**Scalameter:**
```scala
object MyBenchmark extends Bench.ForkedTime {
  performance of "MyOperation" in {
    measure method "methodName" in {
      // test code
    }
  }
}
```

**Gatling:**
```scala
class MySimulation extends Simulation {
  val scn = scenario("MyOperation")
    .exec { session =>
      // test code
      session
    }
  
  setUp(scn.inject(rampUsers(10) during (5 seconds)))
}
```

#### 2. Executor/User Injection

**Scalameter:**
```scala
using(Warmer.Default)
  .withMeasurer(Measurer.Default)
  .exec { /* code */ }
```

**Gatling:**
```scala
setUp(
  scn.inject(
    rampUsers(10) during (5 seconds),  // Ramp-up
    constantUsersPerSec(20) during (10 seconds),  // Constant load
    rampUsersPerSec(10) to 50 during (20 seconds)  // Ramp-up rate
  )
)
```

#### 3. Measurements

**Scalameter:**
- `Measurer.Default` - measures execution time
- `Measurer.MemoryFootprint` - measures memory usage
- Custom measurers for specific metrics

**Gatling:**
- Automatic response time measurement for all operations
- Built-in percentiles (p50, p75, p95, p99, p100)
- Request count, success/failure rates
- Custom metrics via `check` and `assertions`

#### 4. Aggregation and Reporting

**Scalameter:**
```scala
config(
  exec.benchRuns -> 10,
  exec.independentSamples -> 1
)
```

**Gatling:**
```scala
setUp(scn.inject(...))
  .assertions(
    global.responseTime.max.lt(1000),  // Max response time
    global.responseTime.p95.lt(500),   // 95th percentile
    global.successfulRequests.percent.gt(99)  // Success rate
  )
```

#### 5. Data Generation

**Scalameter:**
```scala
val sizes = Gen.range("size")(10000, 20000, 5000)
```

**Gatling:**
```scala
val feeder = csv("data.csv").random
// or
val sizes = Iterator.continually(Map("size" -> (10000 + Random.nextInt(10000))))
```

## Key Differences

1. **Paradigm Shift:**
   - Scalameter: Microbenchmarking framework focused on measuring code execution time
   - Gatling: Load testing framework designed for HTTP but adaptable to any performance testing

2. **Execution Model:**
   - Scalameter: Runs code multiple times, measures each run, aggregates results
   - Gatling: Simulates concurrent users/requests, measures response times, generates reports

3. **Reporting:**
   - Scalameter: Generates regression reports, HTML reports with graphs
   - Gatling: Generates interactive HTML reports with detailed statistics, graphs, and request/response logs

4. **Scala Version Support:**
   - Scalameter: Limited to Scala 2.12
   - Gatling: Full support for Scala 2.13 and Scala 3

## Migration Strategy

1. **Identify Test Scenarios:** Map each Scalameter benchmark to a Gatling scenario
2. **Convert Executors:** Replace Scalameter executors with Gatling injection profiles
3. **Replace Measurements:** Use Gatling's built-in metrics instead of custom measurers
4. **Update Assertions:** Convert Scalameter aggregators to Gatling assertions
5. **Regenerate Reports:** Use Gatling's HTML report generator instead of Scalameter's

## Running Gatling Tests

```bash
# Run all Gatling simulations
sbt "project cli" "Gatling / test"

# Run a specific simulation
sbt "project cli" "Gatling / testOnly *VoteCountingSimulation"

# Generate reports only
sbt "project cli" "Gatling / lastReport"
```

## Benefits of Migration

1. **Modern Scala Support:** Full compatibility with Scala 2.13 and 3
2. **Rich Reporting:** Interactive HTML reports with detailed analytics
3. **Flexible Load Patterns:** Easy to create complex load injection profiles
4. **Active Development:** Gatling is actively maintained and updated
5. **Extensibility:** Easy to extend with custom protocols and checks

