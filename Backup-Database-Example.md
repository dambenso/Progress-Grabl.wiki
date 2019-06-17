
Following is an example of how to use the Backup Database task

``` groovy
    apply plugin: 'io.gitlab.grabl.grabl'
    apply plugin: 'base'


    task createDB(type: io.gitlab.grabl.CreateDatabase) {
        dbName = "sports2020"
        destDir = "${buildDir}/db"
        sourceDb = "$System.env.DLC/sports2020"
        largeFiles = true
    }


    task backupDatabase(type: io.gitlab.grabl.BackupDatabase) {
        dependsOn createDB

        source = "${buildDir}/db/sports2020.db"
        target = "${buildDir}/db/sports2020.bk"
        overwrite = true
    }

    build {
        dependsOn backupDatabase
    }

    clean {
        delete "${buildDir}"
    }

    defaultTasks 'clean', 'build'
```