

Following is an example of how to use the Run ABL Code task

``` groovy
    apply plugin: 'io.gitlab.grabl.grabl'
    apply plugin: 'base'


    task createDB(type: io.gitlab.grabl.CreateDatabase) {
        dbName = "sports2020"
        destDir = "${buildDir}/db"
        sourceDb = "$System.env.DLC/sports2020"
        largeFiles = true
    }

    task connectDB(type: io.gitlab.grabl.DBConnection) {
        dependsOn createDB
        dbName = 'sports2020'
        dbDir = "${buildDir}/db/"
        id = 'sports2020'
        singleUser = true
    }

    task runABL(type : io.gitlab.grabl.RunAbl) {
        dependsOn connectDB

        procedure = file("src/abl/ablrun.p").path
        dbConnections << 'sports2020'
    }

    build {
        dependsOn runABL
    }

    clean {
        delete "${buildDir}"
    }

    defaultTasks 'clean', 'build'
```

Backup database supports the following properties

There are a lot of properties available. See the documentation for [PCT Run](https://github.com/Riverside-Software/pct/wiki/PCTRun) for the full set.

The following child structures are supported as well.

Using environment variables.

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path
        env("bob", "marley")
    }
```

Enabling the profiler.  By default the profiler is not enabled.  You can enable it using the following example.  The profiler will generate it's output to the specified output. Other options such as listings, enabled, description, coverage, and statistics options are supported.

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path

        profiler {
            outputDir = file("${buildDir}/test/profiler")
        }
    }
```

Working with environment variables

It is possible to set environment variables individually or as a map.  The environment variables will be passed to the AVM when it is launched.

When assigning the environment property, all previous values are removed, and the contents of the environment map are copied internally.

Map example

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path

        environment = ["bob" : "marley", "jim" : "morris"]
    }
```

When the "env" function is invoked. An environment variable is added to the existing set of environment variables

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path

        env ("bob", "marley")
        env ("jim", "morris")
    }
```