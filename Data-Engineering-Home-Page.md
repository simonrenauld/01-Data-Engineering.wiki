# 1. Why Data Engineering? 

Data engineering is the development, operation, and maintenance of data
infrastructure, either on-premises or in the cloud (or hybrid or multi-cloud),
comprising databases and pipelines to extract, transform, and load data.
 
Today, Companies and organizations are powered by data. We take information in, analyze it,
manipulate it, and create more as output. All application creates data, whether it is log messages,
metrics, user activity, outgoing messages, geolocations, data has a
story to tell us. To guide us for the next things to be done, we need to get that data to be analyzed. 
This is where Data Engineering is critical in the process of Data Science. 
                                  
The more agile and responsive organizations becomes, the less effort will be spend on moving data around. Users and other teams members other then Data Engineers can then focus on the core business requests. This is why the pipeline is a critical component in the data-driven
enterprise. The flow of data and the ease of the access becomes nearly as important as the data itself.

_Any time scientists disagree, it’s because we have insufficient data. Then we can agree on what kind of data to get; we get the data; and the data solves the problem. Either I’m right, or you’re right, or we’re both wrong. And we move on. Neil deGrasse Tysong_

## 1.1. Databases

**Most production systems,** data will be stored in relational databases. Most proprietary
solutions will use either Oracle or Microsoft SQL Server, while open source solutions
tend to use MySQL or PostgreSQL. 

**For data warehousing**, Amazon Redshift, Google
BigQuery, Apache Cassandra, and other NoSQL databases, such as Elasticsearch deviate
from the traditional rows of relational databases and store data in a columnar format.


## 1.2. Data Processing engines

Data processing engines allow to transform data whether it is in batches
or streams. These engines allow the **parallel execution of transformation tasks**. One of the
most popular engine is Apache Spark. Apache Spark allows to write transformations in Python, Java, and Scala.

Other popular process engines include Apache Storm, which utilizes spouts to read
data and bolts to perform transformations. By connecting them, you build a processing
pipeline. Apache Flink and Samza are more modern stream and batch processing
frameworks that allow to process unbounded streams. An **unbounded stream** is data
that comes in with no known end. Flink and Samza can be used with Apache Kafka.


## 1.3. Data Pipelines Framework and Management Platforms

Python Based tools: 
Apache Airflow
Apache Nifi
Luigi




