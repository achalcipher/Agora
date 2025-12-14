# Gatling Performance Tests

This directory contains Gatling performance tests for the Agora vote counting library.

## Directory Structure

```
performance/
├── VoteCountingSimulation.scala    # Example Gatling simulation
├── GATLING_MIGRATION_GUIDE.md      # Migration guide from Scalameter
└── README.md                        # This file
```

## Running Performance Tests

### Run All Gatling Simulations

```bash
sbt "project cli" "Gatling / test"
```

### Run a Specific Simulation

```bash
sbt "project cli" "Gatling / testOnly *VoteCountingSimulation"
```

### Generate HTML Reports

After running tests, generate reports with:

```bash
sbt "project cli" "Gatling / lastReport"
```

Reports are generated in `modules/cli/target/gatling/results/` and can be viewed in a web browser.

## File Structure for Gatling Simulations

Gatling simulations should be placed in:
- `modules/cli/src/test/scala/org/aossie/agora/performance/`

All simulations must extend `io.gatling.core.scenario.Simulation`.

## Key Gatling Concepts

1. **Simulation**: Main test class (extends `Simulation`)
2. **Scenario**: Defines a sequence of operations to test
3. **setUp**: Configures load injection patterns
4. **inject**: Defines how users/requests are injected (ramp-up, constant, etc.)
5. **assertions**: Performance criteria that must be met

## Example Usage

See `VoteCountingSimulation.scala` for a complete annotated example demonstrating:
- Basic scenario definition
- Multiple load injection patterns
- Performance assertions (including 95th percentile checks)
- Multiple concurrent scenarios

## Migration from Scalameter

Refer to `GATLING_MIGRATION_GUIDE.md` for detailed mapping of Scalameter concepts to Gatling equivalents.

