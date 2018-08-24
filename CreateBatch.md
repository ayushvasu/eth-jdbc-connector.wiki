# Query Smart Contract

To initiate the multiple insert transactions at once, you need to create jdbc statement object
and use addBatch method to add the query statement. "executeBatch" method will initiate the transaction.

**Examples:**
```java
   Statement stmt = conn.createStatement();
    
   stmt.addBatch(query1);
   stmt.addBatch(query2);
   stmt.addBatch(query3);
   stmt.addBatch(query4);
   stmt.addBatch(query5);
   stmt.addBatch(query6);
   stmt.addBatch(query7);
   stmt.addBatch(query8);
    
   int[] output = stmt.executeBatch(); 
```

 "executeBatch" will return Array of int as output, and its values will be according to jdbc standard. For example -3 for "EXECUTION_FAILED" OR 1 for "SUCCESS".
 
 **Note:** You can not rollback the transaction once it started. 