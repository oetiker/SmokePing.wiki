
***

* Over half the questions posted to the [mailing-list](https://oss.oetiker.ch/smokeping/support.en.html) are centered around incorrect file and directory read/write permissions. The short version is that both your **Webserver** _and_ **Smokeping** user need appropriate read-write permissions on the image, RRD and cache directories.

* The [FAQ](https://github.com/oetiker/SmokePing/wiki/FAQ) page gets into this with detailed examples.

* You can view your Smokeping directory permissions with this [shell script](https://github.com/oetiker/SmokePing/wiki/Script-to-check-smokeping-webserver-ACLs).

* We now have a list of [third-party probes](https://github.com/oetiker/SmokePing/wiki/Third-party-probes) not included with Smokeping but which some might find useful or serve as examples to create your own.

***
