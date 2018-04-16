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

Logstash is a dynamic data collection pipeline with an extensible plugin ecosystem and strong Elasticsearch synergy. This
stores the input data and stores the indexed data in the kibana localhost.

Kibana gives the visualization of data through a UI.

## Pre-requisite:

Main dependency for installing the ELK stack is Java. Make sure to install java 8 or above.

Install ElasticSearch, Logstash and kibana. You can follow the steps included in the document.
Check if all the installations are done perfectly.

### Configure Logstash

Next configure the logstash, specify the following sections in the configuration file.

The three sections are:
  input
  filter
  output

**Input:**
In this we can specify the CSV input file that contains the log files. This input is used to index the data for the kibana.

**Filter:** 
We can specify separators and columns present in the input file. we can also change data types of the column. By default kibana takes each column as a textvalue. Mutate is used to convert the datatypes.

**Output:**
In this we need to specify where the indexed log data should be stored and visualized.Here we specified the output in the localhost of kibana. we should also specify the input and output file name.

 
 
## Implementation:

To insert the sleeppattern CSV file data into the elasticsearch you have to notify the Logstash server.



## Kibana:

### Dashboard Page

The Dashboard page displays a collection of saved visualizations. Here you can either add new visualizations or you can use any saved visualization as well.

### Visualize Page

Visualize page enables to visualize the data present in your Elasticsearch indices, in the form of charts, bars, pies etc. Here we can even build the dashboards which will display the related visualizations based on Elasticsearch queries. Here different types of visualization options are provided.

For a bar chart, add an x-axis to choose a term (the ‘raw’ term)

Modify the y-axis filters accordingly and Kibana will show the available attributes to which the filter can apply

