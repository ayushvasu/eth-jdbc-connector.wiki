# Query Smart Contract

Clauses supported with smart contract query are :

- DEPLOY
- CALL

**Note:** DEPLOY and CALL query needs java wrapper class of the smart contract.

**Note:** CALL query also needs address where smart contract is deployed on the blockchain.

**Note:** Any smart contract interaction required keystore path and password passed as property while making connection.

# Create Java Wrapper Class

To create the Java Wrapper class you need to follow these steps

## 1. CREATE API AND BINARY

To generate the wrapper code, compile your smart contract:

    $ solc --bin --abi --optimize --overwrite -o <outputDirectory> <solCFileName>

## 2. CREATE JAVA WRAPPER

Then generate the wrapper code using web3j’s [Command Line Tools:](https://web3j.readthedocs.io/en/latest/command_line.html)

    $ web3j solidity generate <inputDirectory>/<filename>.bin <inputDirectory>/<filename>.abi -o <DEV_HOME>/src/main/java -p <packageName>


# DEPLOY

Now you can and deploy your smart contract:

    DEPLOY SMARTCONTRACT '<classpath_wrapper_classpath>'(<[parameterList](https://github.com/ayushvasu/eth-jdbc-connector/wiki/Ethereum-SmartContract-Query-Guide.md#parameter-list)>) AND WITHASYNC true

**Note:** "AND WITHASYNC true" is optional, if true, will return the compatible future else it will return object value which contains address of smart contract.

**Note:** <classpath_wrapper_class> should be the classpath of the wrapper class and it should be included in classpath of you project.

**Examples:**

    String url = "jdbc:blkchn:ethereum://127.0.0.1:8545";
    String driverClass = "com.impetus.eth.jdbc.EthDriver";
    String query = "DEPLOY SMARTCONTRACT '<classpath_wrapper_classpath>'(<parameterList>)";
    Class.forName(driverClass);
    Properties prop = new Properties();
    prop.put(DriverConstants.KEYSTORE_PATH,"/home/<path>");
    prop.put(DriverConstants.KEYSTORE_PASSWORD, "<password>");
    Connection conn = DriverManager.getConnection(url, prop);
    Statement stmt = conn.createStatement();
    boolean retBool = stmt.execute(query);
    if(retBool) {
    	ResultSet ret = stmt.getResultSet();
    	ret.next();
    	String return_value = ret.getString(1);
    	LOGGER.info("Smart contract has deployed at address :: "+return_value);
    }

# CALL

Now you can and call any of your smart contract function:

    CALL <funtionName> (<[parameterList](https://github.com/ayushvasu/eth-jdbc-connector/wiki/Ethereum-SmartContract-Query-Guide.md#parameter-list)>) USE SMARTCONTRACT '<classpath_wrapper_classpath>' WITH ADDRESS '<smartcontract_address_in_BlockChain>' AND WITHASYNC true

**Note:** "AND WITHASYNC true" is optional, if true, will return the compatible future else it will return object value.


**Examples:**

    String query = "CALL <functionName> (<parameterList>) USE SMARTCONTRACT '<classpath_wrapper_classpath>' WITH ADDRESS '<smartcontract_address_in_BlockChain>' AND WITHASYNC true";
    Class.forName(driverClass);
    Properties prop = new Properties();
    prop.put(DriverConstants.KEYSTORE_PATH,"/home/<path>");
    prop.put(DriverConstants.KEYSTORE_PASSWORD, "<password>");
    Connection conn = DriverManager.getConnection(url, prop);
    Statement stmt = conn.createStatement();
    boolean retBool = stmt.execute(query);
    if(retBool) {
    ResultSet ret = stmt.getResultSet();
    ret.next();
    CompletableFuture return_value = (CompletableFuture) ret.getObject(1);
    while (true) if (return_value.isDone()) {
        	LOGGER.info("Return Value :: " + return_value.get());
        	break;
    	} else {
        	LOGGER.info("Waiting future to complete");
        	Thread.sleep(1000);
    	}
    }

### Parameter List

Comma separated values

| DataType      | Parameter     | Empty  | Example       |
| ------------- |:-------------:| :-----:| ------------: |
| String        | '\<string\>'  |  ''    | 'NewContract' |
| Integer       | \<value\>     |  0     |  123          |
| BIGINTEGER    | \<value\>     |  0     |  123          |
| BOOLEAN 	| \<value\>     |  NA    |  true/false   |
| Bytes 	| HEX('<HEX_VALUE>') | HEX('')  | HEX('0x123') |
| List 		| [comma_seperated_parameters]      |    <'datatype'>[] | [1,2,3] / <'INTEGER'>[]|


**Note:** Empty list should contains the type of the list, passed as string in angular braces.

**Note:** List should contains same type of data value.