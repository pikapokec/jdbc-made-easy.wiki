### Queries

* Pipelined function with parameters

```
List<TestEntity> lst = new EasyPreparedStatement<>(
		"Select * From TABLE(pckTestEasyJDBC.GetTestForSelect(:string,:date,:integer))",
		connection,
		TestEntity.class,
		OracleParameterFactory.stringParameter("string").setValue("A"),
		OracleParameterFactory.dateParameter("date").setValue(new Date()),
		OracleParameterFactory.decimalParameter("integer").setValue(BigDecimal.ZERO)
		).executeAsList();
```

* Classic query
```
lst = new EasyPreparedStatement<TestEntity>(
		"Select * From TEST_4_SELECT",
		connection,
		TestEntity.class
		).executeAsList();
```

* With non-annotated POJO

```
List<TestEntityNoAnnotation> lstNo = new EasyPreparedStatement<>(
		"Select * From TEST_4_SELECT",
		connection,
		TestEntityNoAnnotation.class
		)
		.setOtherClassFields(
				EasyColumnClassFieldFactory.standard("SOME_STRING","someString"),
				EasyColumnClassFieldFactory.standard("JUST_DATE","justDate"),
				EasyColumnClassFieldFactory.standard("SOME_INTEGER","someInteger"),
				EasyColumnClassFieldFactory.standard("CURRENCY","currency"),
				EasyColumnClassFieldFactory.enumeration("STATUS","status",EnumTypes.class,"statusFactory"),
				EasyColumnClassFieldFactory.standard("TS","pointInTime")
		)
		.executeAsList();
```