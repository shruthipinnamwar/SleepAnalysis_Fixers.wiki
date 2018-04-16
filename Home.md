Welcome to the SleepAnalysis_Fixers wiki!

## Team: 

 ### Shruthi Pinnamwar
 ### Bhargavi Reddy Siddipeta
 ### Sharath Koppu
 ### Aravind Sheri



## AIM:
### To display interesting Analytics, interpretations and future prediction on the sleep patterns of an individual.

## Implemented using: 

### Elastic search, Logstash and Kibana

## ELK Stack

Elasticsearch is a distributed, JSON-based search and analytics engine designed for horizontal scalability, maximum reliability, and easy management.

Logstash is a dynamic data collection pipeline with an extensible plugin ecosystem and strong Elasticsearch synergy.

Kibana gives the visualization of data through a UI.

## Pre-requisite:

Main dependency for installing the ELK stack is Java. Make sure to install java 8 or above.

Install ElasticSearch, Logstash and kibana. You can follow the steps included in the document.
Check if all the installations are done perfectly.

## Configure ELK stack

### Configure elasticsearch

<h6> sudo vim /etc/elasticsearch/elasticsearch.yml </h6>

Find the following line and update it with the IP address.

<h6> network.host: 10.0.12.56 <h6>

### Start elasticsearch

<h6>
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service
</h6>

Verify if its working by browsing http://localhost:9200

### Configure Kibana

<h6> sudo vim /etc/kibana/kibana.yml </h6>

Find the following lines and update for the IP address of your server:

<h6>
server.host: "192.168.1.133"
elasticsearch.url: "http://192.168.1.133:9200"
</h6>

### Configure the max heap size:

<title> sudo sysctl -w vm.max_map_count=262144 </title>

### Start Kibana

<h6>
sudo systemctl enable kibana.service
sudo systemctl start kibana.service
</h6>

Verify if kibana is working by pointing to http://localhost:5601

### Configure Logstash

Next configure the logstash, specify the following sections in the configuration file.

The three sections are:
  input
  filter
  output

## Implementation:

To insert the sleeppattern CSV file data into the elasticsearch you have to notify the Logstash server.



## Kibana:

### Dashboard Page

The Dashboard page displays a collection of saved visualizations. Here you can either add new visualizations or you can use any saved visualization as well.

### Visualize Page

Visualize page enables to visualize the data present in your Elasticsearch indices, in the form of charts, bars, pies etc. Here we can even build the dashboards which will display the related visualizations based on Elasticsearch queries. Here different types of visualization options are provided.

For a bar chart, add an x-axis to choose a term (the ‘raw’ term)

Modify the y-axis filters accordingly and Kibana will show the available attributes to which the filter can apply

