# Gatling Setup & Configuration for Agora

This document provides a complete guide to the Gatling setup for performance testing in the Agora codebase, supporting both Scala 2.13 and Scala 3.

## Build Configuration

### 1. SBT Plugin Configuration

**File: `project/plugins.sbt`**

The Gatling SBT plugin has been added:

```scala
addSbtPlugin("io.gatling" % "gatling-sbt" % "4.3.0")
```

This plugin version (4.3.0) is the latest and supports:
- Scala 2.13
- Scala 3.x
- SBT 1.x

### 2. Project Configuration

**File: `build.sbt`**

The `cli` module has been configured with:

```scala
lazy val cli = (project in file("modules/cli"))
  .enablePlugins(GatlingPlugin)
  .settings(
    // Gatling dependencies - compatible with both Scala 2.13 and 3
    libraryDependencies ++= Seq(
      "io.gatling.highcharts" % "gatling-charts-highcharts" % "3.10.5" % "test",
      "io.gatling" % "gatling-test-framework" % "3.10.5" % "test"
    )
  )
```

**Key Points:**
- `GatlingPlugin` is enabled for the `cli` module
- Gatling dependencies are added with `% "test"` scope
- Version 3.10.5 is compatible with both Scala 2.13 and 3
- The plugin automatically configures the test source directory

### 3. Test Configuration

**File: `project/Testing.scala`**

The performance test configuration points to:
```
modules/cli/src/test/scala/org/aossie/agora/performance
```

Gatling simulations should be placed in this directory.

## Directory Structure

```
modules/cli/src/test/scala/org/aossie/agora/performance/
├── VoteCountingSimulation.scala    # Example simulation
├── GATLING_MIGRATION_GUIDE.md      # Scalameter to Gatling mapping
└── README.md                        # Performance tests documentation
```

## Running Gatling Tests

### Basic Commands

```bash
# Run all Gatling simulations
sbt "project cli" "Gatling / test"

# Run a specific simulation
sbt "project cli" "Gatling / testOnly *VoteCountingSimulation"

# Generate HTML report from last run
sbt "project cli" "Gatling / lastReport"

# List available Gatling tasks
sbt "project cli" "Gatling / help"
```

### Report Location

After running tests, HTML reports are generated in:
```
modules/cli/target/gatling/results/[simulation-name]-[timestamp]/
```

Open `index.html` in a web browser to view the interactive report.

## Scala Version Compatibility

### Scala 2.13

All Gatling dependencies and the SBT plugin fully support Scala 2.13.14 (as configured in `build.sbt`).

### Scala 3

All Gatling dependencies and the SBT plugin fully support Scala 3.4.2 (as configured in `build.sbt`).

The same code works for both versions - no version-specific code is required.

## Key Features

1. **Automatic Test Discovery**: Gatling automatically discovers all classes extending `Simulation` in the test source directory
2. **Interactive Reports**: Rich HTML reports with graphs, statistics, and request/response details
3. **Flexible Load Patterns**: Support for ramp-up, constant load, spike tests, and more
4. **Performance Assertions**: Built-in assertions for response times, success rates, and more
5. **Cross-Version Support**: Works seamlessly with both Scala 2.13 and 3

## Next Steps

1. Review `VoteCountingSimulation.scala` for example usage
2. Read `GATLING_MIGRATION_GUIDE.md` to understand Scalameter to Gatling mapping
3. Create your own simulations by extending `Simulation`
4. Run tests and review the generated HTML reports

## Troubleshooting

### Plugin Not Found

If you see errors about `GatlingPlugin` not being found:
1. Ensure `project/plugins.sbt` contains the plugin declaration
2. Run `sbt reload` to reload plugin configuration
3. Verify SBT version compatibility (requires SBT 1.x)

### Dependencies Not Resolved

If dependencies fail to resolve:
1. Run `sbt update` to refresh dependencies
2. Check internet connectivity for Maven Central
3. Verify Scala version compatibility

### Tests Not Running

If tests don't execute:
1. Ensure simulation classes extend `io.gatling.core.scenario.Simulation`
2. Check that files are in the correct directory structure
3. Verify the `GatlingPlugin` is enabled for the `cli` module

## Additional Resources

- [Gatling Official Documentation](https://gatling.io/docs/gatling/)
- [Gatling SBT Plugin](https://gatling.io/docs/gatling/reference/current/extensions/sbt_plugin/)
- Migration Guide: `modules/cli/src/test/scala/org/aossie/agora/performance/GATLING_MIGRATION_GUIDE.md`

