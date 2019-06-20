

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

| Property| Description |
| ------ | ----------- |
| procedure| Required. Path to the procedure to run.  This is dependent on a propath search, so may be relative or absolute |
| environment| Optional. Accepts a map of environment variables to pass to the procedure to run |


Using environment variables.

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path
        env("bob", "marley")
    }
```

Enabling the profiler.  By default the profiler is not enabled.  You can enable it using the following example.

``` groovy
    task runABL(type : io.gitlab.grabl.RunAbl) {

        procedure = file("src/abl/ablrun.p").path

        profiler() {
            outputDir = file("${buildDir}/test/profiler")
        }
    }
```