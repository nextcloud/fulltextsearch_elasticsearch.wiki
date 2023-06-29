# Complete Installation of FullTextSearch_ElasticSearch 


## Installation of the App on Nextcloud

- If installing from the appstore, nothing else is needed to be done in this section. Skip to the next section and install the servlet.

- If installing the app manually (ie. source downloaded from github), you will need to install some dependencies by running the command below in the root folder of the app:

>      composer install


## Installation of the ElasticSearch servlet 

The document is about an installation on Debian using https://www.elastic.co/guide/en/elasticsearch/reference/6.1/deb.html  
_(Please keep me updated of [your installation on other OS](https://www.elastic.co/guide/en/elasticsearch/reference/master/_installation.html))_

>     wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg

>     sudo apt-get install apt-transport-https

>     echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

>     sudo apt-get update && sudo apt-get install elasticsearch=8.6.1

_Note: starting from app version 26, we use the Elasticsearch client version 8.6.1. We recommend to use the same Elasticsearch server version for best compatibility. You can find the currently used ES client version in the [app dependencies](https://github.com/nextcloud/fulltextsearch_elasticsearch/blob/master/composer.json#L29)._

See https://www.elastic.co/guide/en/elasticsearch/reference/8.6/deb.html for more details on how to install Elasticsearch on Debian.

## Installation of Elasticsearch via Docker

An alternative installation method is to install Elastic via [Docker](https://www.docker.com/). You can find the official installation instructions [here](https://www.elastic.co/guide/en/elasticsearch/reference/8.6/docker.html). A ready to use template can be found here: https://github.com/R0Wi/elasticsearch-nextcloud-docker

## Security:

This step will add Basic Authentication (with a login/password) to your ElasticSearch. This step can be bypassed if you have no issue leaving ElasticSearch running with no authentication.

Leaving ElasticSearch without authentication is **NOT** advised in any of those cases:

- you have multiple Nextcloud,
- you bind the daemon to a network,
- user have ssh access to the server,
- malicious script can be uploaded and executed.

There is 2 ways to implement Basic Authentication to your ElasticSearch:

- The official plugin: [x-pack](https://www.elastic.co/guide/en/x-pack/current/xpack-introduction.html) with a 30 day trial license.
- An open-source (GPLv3) plugin: [ReadonlyREST](https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin)


### Security with ReadonlyREST

[Installation of ReadonlyREST](https://github.com/beshu-tech/readonlyrest-docs/blob/master/elasticsearch.md)

_Note: If you cannot find ReadonlyREST available for your current version of elasticsearch, you can downgrade using:_
>     apt-get install elasticsearch=6.1.0

This is a simple configuration so you can index multiple Nextclouds on the same ElasticSearch, each one using it's own index and credentials:
```
readonlyrest:


  access_control_rules:

  - name: Accept requests from cloud1 on my_index
    groups: ["cloud1"]
    indices: ["my_index"]

  - name: Accept requests from cloud2 on another_index
    groups: ["cloud2"]
    indices: ["another_index"]


  users:

  - username: username
    auth_key: username:password
    groups: ["cloud1"]

  - username: test
    auth_key_sha1: a94a8fe5ccb19ba61c4c0873d391e987982fbbd3
    groups: ["cloud2"]
```

Add and **EDIT** those lines into _readonlyrest.yml_ (usually in /etc/elasticsearch/) with **your very own credentials**

This is where you define the login and password for your nextcloud, and the index to reach. In the lines above, we have 2 clouds (cloud1 and cloud2), each one having its own credentials to access its own index (my_index and another_index)

_Note: yaml can be really sensitive to copy and paste, [if you have issue, please use this link](https://raw.githubusercontent.com/nextcloud/fulltextsearch_elasticsearch/master/docs/readonlyrest.yml)_



## ingest-attachment

If you want to index non-plaintext content (PDF, by example) you will need:

>     sudo bin/elasticsearch-plugin install ingest-attachment

Usually, the elasticsearch-plugin executable is in _/usr/share/elasticsearch/bin/_

_Note: in newer versions of Elasticsearch, the ingest-attachment functionallity is already part of the distribution and does not need to be installed separately. See https://www.elastic.co/guide/en/elasticsearch/reference/8.8/processors.html for details_


## Restarting the service

Restart elasticsearch.
