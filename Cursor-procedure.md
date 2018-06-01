### Procedure which returns SYS_REFCURSOR throught out parameter:

```
Procedure P_RefCursor(
	  inNumber      in Number,
	  inText        in VarChar2,
	  inDate        in Date,
	  inoutNumber   in out Number,
	  inoutText     in out VarChar2,
	  inoutDate     in out Date,
	  outNumber     out Number,
	  outText       out VarChar2,
	  outDate       out Date,
	  outCursor     out SYS_REFCURSOR);
```

* Code
```
Parameter inoutNumber = OracleParameterFactory.numberInOutParameter("inoutNumber", BigDecimal.ONE);
Parameter inoutText = OracleParameterFactory.stringInOutParameter("inoutText", "blah blah blah!");
Parameter inoutDate = OracleParameterFactory.dateInOutParameter("inoutDate", new Date());
Parameter outNumber = OracleParameterFactory.numberOutParameter("outNumber");
Parameter outText = OracleParameterFactory.stringOutParameter("outText");
Parameter outDate = OracleParameterFactory.dateOutParameter("outDate");
Parameter cursor = OracleParameterFactory.cursorOutParameter("outCursor");

List<TestEntity> lst = new EasyCallForStoredProcedure<>(
		"pckTestEasyJDBC.P_RefCursor",
		connection,
		TestEntity.class,
		OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE),
		OracleParameterFactory.stringParameter("inText","It is a test!"),
		OracleParameterFactory.dateParameter("inDate",new Date()),
		inoutNumber,inoutText,inoutDate,
		outNumber, outText, outDate,
		cursor)
		.executeAsList(cursor);

System.out.println("\tinoutNumber " + inoutNumber.value);
System.out.println("\tinoutText " + inoutText.value);
System.out.println("\tinoutDate " + inoutDate.value);
System.out.println("\toutNumber " + outNumber.value);
System.out.println("\toutText " + outText.value);
System.out.println("\toutDate " + outDate.value);

for (TestEntity a : lst)
	System.out.println("\t"+a);
```
