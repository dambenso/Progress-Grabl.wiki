# Quickstart Guide

## To use this plugin locally:

1. Clone this repository to your local filesystem

2. `cd` into the `Progress-Grabl` repository and run `./gradlew build`
  - This will build up the jars of this plugin in `Progress-Grabl/build/libs`. The version number will be shown in the build log, which will look something like: `Inferred project: grabl, version: 0.2.0-dev+develop.4f6aab9`. This version number will be important in the next step.
  - `./gradlew build` will build jars and run the unit tests. To simply build the jars, run `./gradlew assemble`

3. In your local filesystem, create a gradle standalone project.
  - This can be done by either running `gradle init` or by simply creating your own `build.gradle` in a directory.

4. Add the folder containing the jars as a repository and add Progress-Grabl to your classpath by adding this code to your `build.gradle`:

`buildscript {`
    `repositories {`
        `flatDir { dirs '/path/to/Progress-Grabl/build/libs/' }`
    `}`
    `dependencies {`
        ``
        `classpath "io.gitlab.grabl:grabl:0.2.0-dev+develop.4f6aab9"`
    `}`
`}`

`allprojects {`
    `repositories {`
        `jcenter()`
    `}`
`}`

    buildscript {
        repositories {
            flatDir { dirs '../Progress-Grabl/build/libs/' }
        }
        dependencies {
            // Remember to replace this version number with your own version
            classpath "io.gitlab.grabl:grabl:0.2.0-dev+develop.4f6aab9"
        }
    }
    
    allprojects {
        repositories {
            jcenter()
        }
    }

