# Java and Playwright practice

This folder contains a Maven project for Playwright browser tests and standalone Java exercises.

## Setup

Run these commands from the `JAVA` folder, where `pom.xml` lives. Use JDK 25 and Maven on your `PATH`. Check that Maven is using Java 25 in the output of `mvn -version`.

```sh
java -version
mvn -version
mvn exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install chromium"
```

Install Chromium before the first browser test run and after upgrading Playwright. Surefire disables automatic browser downloads during tests. The current smoke test opens a visible browser, so run it from a session with a graphical display.

If `mvn test` reports `Executable doesn't exist` under `.cache/ms-playwright/`, run the Chromium install command above as the same user who runs Maven. The `sun.misc.Unsafe` warning from Maven's bundled Guava is separate from the missing browser error.

## Run the tests

**Running the current smoke test submits a new event to the live EventHub practice site.** Use an account authorized to create events there. The test currently reads its sign-in credentials and event values directly from the source file. Check the account and event date before running it, and keep credentials out of commits.

```sh
# Run all Maven tests
mvn test

# Run the smoke test class
mvn -Dtest=PlaywrightSmokeTest test

# Compile the tests without running them
mvn test-compile
```

Maven prints the test summary in the terminal and writes detailed reports to `target/surefire-reports/`.

### Test inventory

| Test | What it checks |
| --- | --- |
| [`PlaywrightSmokeTest#loadingLoginPage`](src/test/java/com/example/PlaywrightSmokeTest.java) | Checks the EventHub login page title, signs in, verifies the Browse Events link, and checks for the success message after creating an event through the admin form. |

When adding a test, put its JUnit class under `src/test/java/` in the directory matching its package, use a class name ending in `Test`, and add an inventory row with its source link, purpose, and any special prerequisites or side effects.

## Run the standalone Java exercises

The exercises in `testjava/` run directly with the JDK. `checkreference` demonstrates string operations and calls a method from `methoddemo`. The `test` class exercises constructors, arrays, and lists.

```sh
javac -d target/java-demos testjava/methoddemo.java testjava/checkreference.java testjava/test.java
java -cp target/java-demos testjava.checkreference
java -cp target/java-demos testjava.test
```

`Playwright/PlaywrightFramework.java` is an empty placeholder. The runnable browser test lives under `src/test/java/`.
# playwright-testng-framework
