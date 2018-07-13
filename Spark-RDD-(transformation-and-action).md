### Transformation 

There are two types of transformations:

Narrow transformation – In Narrow transformation, all the elements that are required to compute the records in single partition live in the single partition of parent RDD. A limited subset of partition is used to calculate the result. Narrow transformations are the result of map(), filter().

![](https://data-flair.training/blogs/wp-content/uploads/spark-narrow-transformation-2.jpg)

Wide transformation – In wide transformation, all the elements that are required to compute the records in the single partition may live in many partitions of parent RDD. The partition may live in many partitions of parent RDD. Wide transformations are the result of groupbyKey() and reducebyKey().

![](https://data-flair.training/blogs/wp-content/uploads/spark-wide-transformation-1.jpg)


### Difference between GroupByKey and ReduceByKey

**example code for GroupByKey() and ReduceByKey() **

val words = Array("one", "two", "two", "three", "three", "three")

val wordPairsRDD = sc.parallelize(words).map(word => (word, 1))

val wordCountsWithReduce = wordPairsRDD
  .reduceByKey(_ + _)
  .collect()

val wordCountsWithGroup = wordPairsRDD
  .groupByKey()
  .map(t => (t._1, t._2.sum))
  .collect()

The difference is as following diagram. 
reduceByKey() workds better for large dataset.  Notice how pairs on the same machine with the same key are combined (by using the lamdba function passed into reduceByKey) before the data is shuffled. Then the lamdba function is called again to reduce all the values from each partition to produce one final result.

On the other hand, when calling groupByKey - all the key-value pairs are shuffled around. This is a lot of unnessary data to being transferred over the network.

![](https://databricks.gitbooks.io/databricks-spark-knowledge-base/content/images/group_by.png)

![](https://databricks.gitbooks.io/databricks-spark-knowledge-base/content/images/reduce_by.png)


### Action 

An action is one of the ways of sending data from Executer to the driver. Executors are agents that are responsible for executing a task. While the driver is a JVM process that coordinates workers and execution of the task.


### Reference : (Very good)

https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/


