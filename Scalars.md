### Single data field - scalar

* Old date
```
java.util.Date d = new EasyPreparedStatement<java.util.Date>(
		"Select SysDate From DUAL",
		connection,
		java.util.Date.class).
		executeAsScalar();
System.out.println("Date: " + d);
```

* LocalDate
```
LocalDate ld = new EasyPreparedStatement<LocalDate>(
		"Select SysDate From DUAL",
		connection,
		LocalDate.class).
		executeAsScalar();
System.out.println("LocalDate: " + ld);

LocalDateTime ldt = new EasyPreparedStatement<LocalDateTime>(
		"Select SysDate From DUAL",
		connection,
		LocalDateTime.class).
		executeAsScalar();
System.out.println("LocalDateTime: " + ldt);
```

* Currency
```
BigDecimal bd = new EasyPreparedStatement<BigDecimal>(
		"Select -1/3 From DUAL",
		connection,
		BigDecimal.class).
		executeAsScalar();
System.out.println("BigDecimal: " + bd);
```

* Integer
```
Integer i = new EasyPreparedStatement<Integer>(
		"Select 1234 From DUAL",
		connection,
		Integer.class).
		executeAsScalar();
System.out.println("Integer: " + i);
```

* String
```
String s = new EasyPreparedStatement<String>(
		"Select 'This is it!' From DUAL",
		connection,
		String.class).
		executeAsScalar();
System.out.println("String: " + s);
```