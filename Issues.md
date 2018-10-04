* Elastic Search container may exit first time, with log containing :

> ERROR: [1] bootstrap checks failed
> [1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

RESOLUTION : Run : `sudo sysctl -w vm.max_map_count=262144`

To make permanent, set this in : `sudo vi /etc/sysctl.conf`
