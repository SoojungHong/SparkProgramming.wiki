1. when val sqlContext = new org.apache.spark.sql.hive.HiveContext(sc) throw Error as below 
error: object hive is not a member of package org.apache.spark.sql
(reason) 
Because of hive's dependencies it is not compiled into the spark binary by default you have to build it yourself. Quote from the website



------------------------------------
Building With Hive and JDBC Support
------------------------------------
(reference : https://spark.apache.org/docs/1.6.2/building-spark.html#building-with-hive-and-jdbc-support )
To enable Hive integration for Spark SQL along with its JDBC server and CLI, add the -Phive and Phive-thriftserver profiles to your existing build options. By default Spark will build with Hive 1.2.1 bindings.

# Apache Hadoop 2.4.X with Hive 1.2.1 support
mvn -Pyarn -Phadoop-2.4 -Dhadoop.version=2.4.0 -Phive -Phive-thriftserver -DskipTests clean package

---------------

https://stackoverflow.com/questions/34793236/spark-shell-object-xxx-is-not-a-member-of-package-yyy


Try using --driver-library-path on your command line when executing the shell as explained here.

And you can get similar help using ./spark-shell --help


