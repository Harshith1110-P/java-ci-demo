# Java CI Demo

A minimal Java 17 Maven project demonstrating automated code checks and unit tests with GitHub Actions.

## Requirements

- JDK 17
- Maven 3.8+

## Run locally

```bash
mvn clean verify
```

The Maven `verify` lifecycle runs:
1. Checkstyle during `validate` (code conventions).
2. JUnit 5 tests during `test`.
3. Maven build verification.

Run the application:

```bash
mvn -q exec:java -Dexec.mainClass=com.example.App
```

Alternatively, compile and run the `com.example.App` class from your IDE.

## GitHub Actions

The workflow at `.github/workflows/ci.yml` runs on every push, every pull request, and manual dispatch.

In GitHub, open **Actions → Java CI → Code check and unit tests** to view the run and its logs. A successful run displays a green check mark.

## Expected successful workflow result

After pushing this project to GitHub, the job should show:

```text
Java CI
└── Code check and unit tests
    ├── Check out repository                         ✓
    ├── Set up Java 17                                ✓
    └── Run code check, unit tests, and build         ✓

BUILD SUCCESS
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
```

This is the expected result, not a live GitHub Actions run. The workflow runs only after the repository is pushed to GitHub.
