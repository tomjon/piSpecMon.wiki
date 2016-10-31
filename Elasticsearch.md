* **elasticsearch is no longer used** *

Elasticsearch is used as a NoSQL data store on the Raspberry Pi to store and query spectrum data and software settings. (See <https://www.elastic.co/guide/index.html>) The current version being used is 2.1.0

Before installing the required version, any old versions should be removed first. Also, this version required Java 8.

To install on a fresh Pi:

* Remove old version: `sudo apt-get remove elasticsearch`
* Install Java 8: `sudo apt-get install openjdk-8-jre`
* Download the Elasticsearch 2.1.0 [tarball](https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.1.0/elasticsearch-2.1.0.tar.gz)
* Untar the tarball: `tar xvfz elasticsearch-2.1.0.tar.gz`
* For systemd, create symbolic link in ~ses: `ln -s elasticsearch-2.1.0 elasticsearch`
* Install delete-by-query plugin in ~ses: `elasticsearch/bin/plugin install delete-by-query`
* Copy systemd service definition: `sudo cp psm.elasticsearch.service /lib/systemd/system`
* Reload daemons: `sudo systemctl daemon-reload`
* Enable service: `sudo systemctl enable psm.elasticsearch.service`
* Start service: `sudo systemctl start psm.elasticsearch.service`

