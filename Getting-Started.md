To start using Kheera BDD in your Android project, follow these steps:

Add the dependency to your project's build.gradle file:

```gherkin
    compile 'com.andrewjc:kheera-test-runner:1.0.0'
```

Enable the test runner in your build.gradle file by populating the android.defaultConfig.testInstrumentationRunner property:

```gradle
    android {
        defaultConfig {
            ...
            testInstrumentationRunner "com.kheera.KheeraRunner"
            testApplicationId "com.[yourapp].test"
        }
    }
```

You can now run Kheera BDD based tests. The test runner will run bdd tests along with any existing instrumentation tests, unit tests etc.

    $ ./gradlew clean assemble connectedAndroidTest
