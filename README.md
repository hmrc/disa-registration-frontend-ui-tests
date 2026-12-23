# disa-registration-frontend-ui-tests

disa-registration-frontend UI journey tests.

## Pre-requisites

### Services

Start Mongo Docker container as follows:

```bash
docker run --rm -d -p 27017:27017 --name mongo percona/percona-server-mongodb:7.0
```

Start `DISA_REGISTRATION_ALL` services as follows:

```bash
sm2 --start DISA_REGISTRATION_ALL
```

## Tests

Run tests as follows:

* Argument `<browser>` must be `chrome`, `edge`, or `firefox`.
* Argument `<environment>` must be `local`, `dev`, `qa` or `staging`.

```bash
sbt clean -Dbrowser="<browser>" -Denvironment="<environment>" test testReport
```

### Using the test script

Alternatively, use `run_tests.sh`, which cleans the project, runs the tests and generates the test report:

```bash
./run_tests.sh <browser> <environment>
```

Both arguments are optional. `<browser>` defaults to `chrome` and `<environment>` defaults to `local`, so to run the tests locally in Chrome:

```bash
./run_tests.sh
```

Arguments are positional, so `<browser>` must be provided in order to set `<environment>`. For example, to run the tests locally in Firefox:

```bash
./run_tests.sh firefox local
```

### Running a single spec

```bash
sbt clean -Dbrowser="chrome" -Denvironment="local" "testOnly uk.gov.hmrc.ui.disa.specs.FullRegistrationJourneySpec" testReport
```

## Scalafmt

Check all project files are formatted as expected as follows:

```bash
sbt scalafmtCheckAll scalafmtCheck
```

Format `*.sbt` and `project/*.scala` files as follows:

```bash
sbt scalafmtSbt
```

Format all project files as follows:

```bash
sbt scalafmtAll
```

## License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").