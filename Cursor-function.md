### Oracle function that returns SYS_REFCURSOR:
```
Function F_RefCursor(
  inNumber      in Number,
  inText        in VarChar2,
  inDate        in Date,
  inoutNumber   in out Number,
  inoutText     in out VarChar2,
  inoutDate     in out Date,
  outNumber     out Number,
  outText       out VarChar2,
  outDate       out Date) RETURN SYS_REFCURSOR;
```

* Call method

```
Parameter cursor = OracleParameterFactory.cursorReturnParameter("cursor");
Parameter inoutNumber = OracleParameterFactory.numberInOutParameter("inoutNumber", BigDecimal.ONE);
Parameter inoutText = OracleParameterFactory.stringInOutParameter("inoutText", "blah blah blah!");
Parameter inoutDate = OracleParameterFactory.dateInOutParameter("inoutDate", new Date());
Parameter outNumber = OracleParameterFactory.numberOutParameter("outNumber");
Parameter outText = OracleParameterFactory.stringOutParameter("outText");
Parameter outDate = OracleParameterFactory.dateOutParameter("outDate");

List<TestEntity> lst = new EasyCallForStoredProcedure<>(
		"pckTestEasyJDBC.F_RefCursor",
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

* Case with no POJO annotations
```
List<TestEntity> lst = new EasyCallForStoredProcedure<>(
		"pckTestEasyJDBC.F_RefCursor",
		connection,
		TestEntity.class,
		OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE),
		OracleParameterFactory.stringParameter("inText","It is a test!"),
		OracleParameterFactory.dateParameter("inDate",new Date()),
		inoutNumber,inoutText,inoutDate,
		outNumber, outText, outDate,
		cursor)
		.setOtherClassFields(
				EasyColumnClassFieldFactory.standard("SOME_STRING","someString"),
				EasyColumnClassFieldFactory.standard("JUST_DATE","justDate"),
				EasyColumnClassFieldFactory.standard("SOME_INTEGER","someInteger"),
				EasyColumnClassFieldFactory.standard("CURRENCY","currency"),
				EasyColumnClassFieldFactory.enumeration("STATUS","status",EnumTypes.class,"statusFactory"),
				EasyColumnClassFieldFactory.standard("TS","pointInTime")
		)
		.executeAsList(cursor);
```

* Nested properties
```
		List<TestSelectNested> lst = new EasyCallForStoredProcedure<>(
				"pckTestEasyJDBC.F_RefCursor",
				connection,
				TestSelectNested.class,
				OracleParameterFactory.numberParameter("inNumber",BigDecimal.ONE),
				OracleParameterFactory.stringParameter("inText","It is a test!"),
				OracleParameterFactory.dateParameter("inDate",new Date()),
				inoutNumber,inoutText,inoutDate,
				outNumber, outText, outDate,
				cursor)
				.setOtherClassFields(
						EasyColumnClassFieldFactory.nested("SOME_STRING","someString"),
						EasyColumnClassFieldFactory.nested("JUST_DATE","twice.data.data.justDate"),
						EasyColumnClassFieldFactory.nested("SOME_INTEGER","twice.data.data.someInteger"),
						EasyColumnClassFieldFactory.nested("CURRENCY","once.data.currency"),
						EasyColumnClassFieldFactory.nestedEnumeration("STATUS","once.data.status",EnumTypes.class,"statusFactory"),
						EasyColumnClassFieldFactory.nested("TS","once.data.pointInTime")
				)
				.executeAsList(cursor);
```