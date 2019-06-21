
An "abl" task is provided where default configuration can be supplied.

Configuring default PROPATH

``` gradle
   abl {
     // Example PROPATH that includes bin and src directories 
     propath = files(['bin', 'src'])
   }

```

Configuring default OpenEdge installation directory.  You can specify the default openedge installation directory.  If not specified, then it defaults back to the environment variable value of DLC.

``` gradle
    abl {
        dlcHome = "$System.env.DLC"
    }

```


