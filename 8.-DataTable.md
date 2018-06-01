### Query result set is buffered in a special data container.

```
EasyDataTable table = new EasyPreparedStatement<EasyDataTable>(
		"Select * From TABLE(pckTestEasyJDBC.GetTestForSelect(:string,:date,:integer))",
		connection,
		EasyDataTable.class,
		OracleParameterFactory.stringParameter("string").setValue("A"),
		OracleParameterFactory.dateParameter("date").setValue(new Date()),
		OracleParameterFactory.decimalParameter("integer").setValue(BigDecimal.ZERO)
).dataTable();
```

* access to data
```
System.out.println("Data:");
for (int row = 0; row < table.size(); row++)
{
	Object[] record = table.getRow(row);
	for (int idx = 0; idx < record.length; idx++)
		System.out.print("\t" + table.columns[idx].name + "=" + record[idx] + " [" + table.columns[idx].clazz.getSimpleName() + "];");
	System.out.println();
}
```

* access through Stream

```
System.out.println("Stream:");
table.getStream().forEach(e ->
		{
			for (int idx = 0; idx < e.length; idx++)
				System.out.print("\t" + table.columns[idx].name + "=" + e[idx] + " [" + table.columns[idx].clazz.getSimpleName() + "];");
			System.out.println();
		}
);
```

* Scalars
```
Object o = table.getField(0,"CURRENCY");
System.out.println("Record 0, field CURRENCY: " + o);

BigDecimal bd = table.getBigDecimal(0,"CURRENCY");
System.out.println("Record 0, field CURRENCY: " + bd);
```