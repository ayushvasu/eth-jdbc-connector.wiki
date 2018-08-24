# Ethereum Spark Connector

This library lets you expose ethereum tables provided by eth-jdbc-driver as Spark RDDs, lets you select large number of block range in distributed environment, and execute arbitrary SQL queries in your Spark applications.

Building ethereum-spark-connector
==========================
- [Download](https://github.com/Impetus/eth-jdbc-connector/archive/master.zip) sourcecode or use `git clone https://github.com/Impetus/eth-jdbc-connector.git`
- build it using `mvn clean install` 

## Getting Started
- Navigate to [examples](https://github.com/Impetus/eth-jdbc-connector/tree/master/eth-jdbc-examples) folder
- Run [`EthSparkExample.scala`](https://github.com/Impetus/eth-jdbc-connector/blob/master/eth-jdbc-examples/src/main/scala/com/impetus/blkchn/eth/EthSparkExample.scala) for quick start

To use Ethereum Spark connector in a maven project, add the following maven dependency in your project:
  
  ```XML
  <dependency>
    <groupId>com.impetus.eth</groupId>
    <artifactId>eth-spark-connector</artifactId>
    <version>${ethjdbcdriver.version}</version>
  </dependency>
  ```
  
  ## Creating the RDD and Data Frame with eth-spark-connector
  
  To get etheruem table in spark you need to follow these steps
  
  1. Create the ReadConf object
      ```scala
      import org.apache.spark.sql.eth.EthSpark.implicits._
      
      val readConf = ReadConf(<splitCount>, <fetchSizeInRows>, "select * from block")
      ```
      
      **Note:** First argument is splitCount(number of partition). For example Some(10) or None

      **Note:** Second argument is fetchSizeInRows per partition. For example Some(1000) or None
     
      **Note:** Third argument is sql query. Give where clause for smaller output.
      
      **Note:** *Use simple eth jdbc query with where clause, try to omit out group by and aggregation function, such as sum and count, for unexpected output.*
      
      **Note:** "org.apache.spark.sql.eth.EthSpark.implicits" for DefaultPartition implicits
                    
  2. Load Rdd with EthSpark Or use spark session to load data frame
    
     ```scala
     //Create RDD
     val rdd = EthSpark.load[Row](<sparkContext>, readConf, Map("url" -> "jdbc:blkchn:ethereum://127.0.0.1:8545"))
     ```
    
     ```scala
     //Create DataFrame
     val option = readConf.asOptions() ++ Map("url" -> "jdbc:blkchn:ethereum://127.0.0.1:8545")
     val df = spark.read.format("org.apache.spark.sql.eth").options(option).load()    
     ```
        
  ## Saving Data Frame to initiate insert transaction
  
  Data Frame which you want to store should have four values first for address, second for ether value to transfer, third for unit and fourth for async.

   ```scala
    var dataFrameToStore = spark.createDataFrame(Seq(
              ("<address>", <ethers>, <unit>, <async>),
              ("<address>", <ethers>, <unit>, <async>)
            )).toDF("toaddress", "value", "unit", "async")
            
    EthSpark.save(dataFrameToStore, Map(
              "url" -> "jdbc:blkchn:ethereum://127.0.0.1:8545",
              "KEYSTORE_PATH" -> "<Path To Keystore>",
              "KEYSTORE_PASSWORD" -> "<password>"))
   ```