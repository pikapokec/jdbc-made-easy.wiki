### Large Objects

* BLOB
```
byte[] blob = new EasyPreparedStatement<>(
		"Select RAW_DATA From TEST_CLOB_BLOB Where ID=:id",
		connection,
		byte[].class,
		OracleParameterFactory.integerParameter("id",1))
		.blobScalar();
System.out.println("BLOB Length: " + blob.length);
```

* CLOB

```
String clob = new EasyPreparedStatement<>(
		"Select TEXT_DATA From TEST_CLOB_BLOB Where ID=:id",
		connection,
		String.class,
		OracleParameterFactory.integerParameter("id",1))
		.clobScalar();
System.out.println("CLOB Length: " + clob.length());
```

* LOBs throught procedure

```
Procedure P_Lob_Procedure(
	  inId          in Integer,
	  outBLOB       out BLOB,
	  outCLOB       out CLOB);
```
```
Parameter outBLOB = new Parameter("outBLOB", OracleParameterFactory.BLOB, Enums.PARAMETER_DIRECTION.OUT);
Parameter outCLOB = new Parameter("outCLOB", OracleParameterFactory.CLOB, Enums.PARAMETER_DIRECTION.OUT);
new EasyCallForStoredProcedure<Object>(
		"pckTestEasyJDBC.P_Lob_Procedure",
		connection,
		Object.class,
		OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE),
		outBLOB,outCLOB)
		.execute();
blob = Lobs.convertBlobParameterToArrayAndFree(outBLOB);
clob = Lobs.convertClobParameterToStringAndFree(outCLOB);
System.out.println("BLOB Length: " + blob.length);
System.out.println("CLOB Length: " + clob.length());
```