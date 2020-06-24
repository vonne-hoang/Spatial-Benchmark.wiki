# Steps to set up an AWS instance
1. In terminal, give permissions: 
    1. `security import geoycsb_key_1.pem -k ~/Library/Keychains/login.keychain`
    1. `chmod 400 geoycsb_key_1.pem`
1. SSH into the instance with `ssh -i <key-pair name>.pem ubuntu@<public DNS of instance>`
1. Inside the instance, install mongodb: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/ , https://docs.mongodb.com/guides/server/install/
1. Make database directories. Use an easy naming convention, because you'll be making a lot of these...
    1. `sudo mkdir -p /data/shard01S1`
    1. `sudo chown -R $USER /data/shard01S1`
1. To add dataset files, do the following commands:
    1. `sudo mkdir -p /data/jsons`
    1. `sudo chown -R $USER /data/jsons`
    1. [in macOS] `scp -i ~/<your path to key here>/<keyname here>.pem ~/<your path to dataset here>/<dataset filename here> ubuntu@<public DNS of instance>:/data/jsons`
1. Import the dataset files:
    1. `mongoimport --db graffitiDB --collection <yourcollectionhere> --type json --file /data/jsons/<dataset filename here>`
1. To keep from timing out, do:
    1. `sudo vim /etc/ssh/sshd_config`
    1.  Add to the bottom `ClientAliveInterval 60` 
    1.	Restart the ssh
1. To give GeoYCSB access:
    1. `sudo vim /etc/mongod.conf`
    1. Change `bindIp: 0.0.0.0`
    1. And `maxIncomingConnections: 999999`
1. Expand ulimit:
    1. `sudo vim /etc/security/limits.conf`
    1. Add:

       `*                  soft    nproc        unlimited`

       `*                  hard    nproc        unlimited`

       `*               soft    nofile          999999`

       `*               hard    nofile          999999`

       `*               soft    memlock         unlimited`

       `*               hard    memlock         unlimited`

       `*               soft    stack           unlimited`

1. `sudo vim /etc/pam.d/common-session`
    1. Add:
       `session required        pam_limits.so`
    1. Reboot
1. You most likely also have to modify your sysctl.conf configurations if your instance's OS is Linux. This can vary depending on your setup. You can check out these links: 
    * https://severalnines.com/database-blog/optimizing-your-linux-environment-mongodb 
    * https://www.percona.com/blog/2016/08/12/tuning-linux-for-mongodb/ 

   They will explain a bit and you can use them as a guide. If you are not trying to optimize throughput and are only testing if GeoYCSB works, you probably don't have to tune your sysctl.