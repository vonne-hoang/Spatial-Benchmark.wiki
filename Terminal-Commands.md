# Terminal Commands for Running MongoDB with Sharding

Make sure your configurations are all set up first, including folders to store MongoDB database in /data/. Port numbers and dbpath names can be changed, just make sure they match up. I'm using something like port 27019-27032. 

Then:

### Config Server
On each configsvr set node (3):

`mongod --configsvr --replSet configSet --dbpath /data/confdb --bind_ip localhost,<machine's private IP address here> --port 27019`

On one node:

`mongo --port 27019`

`rs.initiate()`

* Change --dbpath and --port as necessary.

### Shard Replica Sets
On each shard set node (3):

`mongod --shardsvr --replSet shard01 --bind_ip localhost,<machine's private IP address here> --dbpath /data/shard01db --port 27020`

On one node:

`mongo --port 27020`

Repeat for all n shards.

* Change `--dbpath` and `--port` as necessary.

### Mongos
`mongos –configdb configSet/<VM1 IP>:27019,<VM2 IP>:27019,<VM3 IP>:27019 --bind_ip localhost,<machine's private IP address here>`

* Change port #s as necessary. Use configSet ports.

To add indexes:

* `db.incidents.createIndex( {geometry: "2dsphere"} )`

* `db.buildings.createIndex( {geometry: "2dsphere"} )`

To add shard:

* `sh.addShard( "shard01/<ALL ips:port#>" )`

Other helpful diagnostic commands run on terminal:

* `mongostat 5 -o='host,query,conn,set,time' --discover`

