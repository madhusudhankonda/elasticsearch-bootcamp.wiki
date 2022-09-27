# Elasticsearch 

- [Installing Elasticsearch by Downloading Binary](#Binary-Installation)
- [Running the Elasticsearch](#Running-the-Elasticsearch )

# Kibana 
- [Installing Kibana by Downloading Binary](#Kibana-Binary-Installation)
- [Running Kibana UI](#Running-Kibana)

## Binary Installation

1. Download the latest and greatest Elasticsearch binary from [Elasticsearch downloads](https://www.elastic.co/downloads/elasticsearch) page
2. Unzip the binary/zip to your fav folder
3. To switch off the security, set the `xpack.security.enabled: false` property in `config/elasticsearch.yml`.
> :warning: **PLEASE DO NOT disable security in PRODUCTION**

## Running the Elasticsearch 

Go to bin directory and issue the follow command: `./elasticsearch` (for *nix based OSs)

# Kibana 

## Kibana Binary Installation 

1. Download the Kibana binary from [Elasticsearch](https://www.elastic.co/downloads/kibana) page
2. Unzip the binary/zip to your fav folder

## Running Kibana

Once the elasticsearch is up and running, go to bin directory and issue the follow command: `./kibana` (for *nix based OSs)
