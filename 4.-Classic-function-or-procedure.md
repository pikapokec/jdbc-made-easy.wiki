### Stored procedure with scalar parameters.

* Function

```
Function F_Function(
	  inNumber      in Number,
	  inText        in VarChar2,
	  inDate        in Date,
	  inoutNumber   in out Number,
	  inoutText     in out VarChar2,
	  inoutDate     in out Date,
	  outNumber     out Number,
	  outText       out VarChar2,
	  outDate       out Date) RETURN VarChar2;
```

```
// Inputs
Parameter inNumber = OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE);
Parameter inText = OracleParameterFactory.stringParameter("inText","It is a test!");
Parameter inDate = OracleParameterFactory.dateParameter("inDate",new Date());

// Inputs Outputs
Parameter inoutNumber = OracleParameterFactory.numberInOutParameter("inoutNumber", BigDecimal.ONE);
Parameter inoutText = OracleParameterFactory.stringInOutParameter("inoutText", "bla bla bla!");
Parameter inoutDate = OracleParameterFactory.dateInOutParameter("inoutDate", new Date());

// Outputs
Parameter outNumber = OracleParameterFactory.numberOutParameter("outNumber");
Parameter outText = OracleParameterFactory.stringOutParameter("outText");
Parameter outDate = OracleParameterFactory.dateOutParameter("outDate");
Parameter result = OracleParameterFactory.stringReturnParameter("result");

new EasyCallForStoredProcedure<Object>(
		"pckTestEasyJDBC.F_Function",
		connection,
		Object.class,
		inNumber, inText, inDate,
		inoutNumber,inoutText,inoutDate,
		outNumber, outText, outDate,
		result)
	.execute();

System.out.println("\tinoutNumber " + inoutNumber.value);
System.out.println("\tinoutText " + inoutText.value);
System.out.println("\tinoutDate " + inoutDate.value);
System.out.println("\toutNumber " + outNumber.value);
System.out.println("\toutText " + outText.value);
System.out.println("\toutDate " + outDate.value);
System.out.println("\tresult " + result.value);
```

* Procedure
```
Procedure P_Procedure(
	  inNumber      in Number,
	  inText        in VarChar2,
	  inDate        in Date,
	  inoutNumber   in out Number,
	  inoutText     in out VarChar2,
	  inoutDate     in out Date,
	  outNumber     out Number,
	  outText       out VarChar2,
	  outDate       out Date,
	  result        out VarChar2);
```

```
Parameter inNumber = OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE);
Parameter inText = OracleParameterFactory.stringParameter("inText","It is a test!");
Parameter inDate = OracleParameterFactory.dateParameter("inDate",new Date());

Parameter inoutNumber = OracleParameterFactory.numberInOutParameter("inoutNumber", BigDecimal.ONE);
Parameter inoutText = OracleParameterFactory.stringInOutParameter("inoutText", "bla bla bla!");
Parameter inoutDate = OracleParameterFactory.dateInOutParameter("inoutDate", new Date());

Parameter outNumber = OracleParameterFactory.numberOutParameter("outNumber");
Parameter outText = OracleParameterFactory.stringOutParameter("outText");
Parameter outDate = OracleParameterFactory.dateOutParameter("outDate");
Parameter result = OracleParameterFactory.stringOutParameter("result");

new EasyCallForStoredProcedure<Object>(
		"pckTestEasyJDBC.P_Procedure",
		connection,
		Object.class,
		inNumber, inText, inDate,
		inoutNumber,inoutText,inoutDate,
		outNumber, outText, outDate,
		result)
		.execute();

System.out.println("\tinoutNumber " + inoutNumber.value);
System.out.println("\tinoutText " + inoutText.value);
System.out.println("\tinoutDate " + inoutDate.value);
System.out.println("\toutNumber " + outNumber.value);
System.out.println("\toutText " + outText.value);
System.out.println("\toutDate " + outDate.value);
System.out.println("\tresult " + result.value);
```