### Annotated
```
@EasyRow
public class TestEntity
{

	@EasyColumn(name="SOME_STRING")
	private String someString;

	@EasyColumn(name="JUST_DATE")
	private LocalDate justDate;
	
	@EasyColumn(name="SOME_INTEGER")
	private Integer someInteger;
	
	@EasyColumn(name="CURRENCY")
	private BigDecimal currency;
	
	@EasyColumn(name="STATUS",enumFactoryClass=EnumTypes.class,staticEnumMethod="statusFactory")
	private EnumTypes.Status status;

	@EasyColumn(name="TS")
	private LocalDateTime pointInTime;

... getters / setters

	@Override
	public String toString()
	{
		return "TestEntity{" +
				"someString='" + someString + '\'' +
				", justDate=" + justDate +
				", someInteger=" + someInteger +
				", currency=" + currency +
				", status=" + status +
				", pointInTime=" + pointInTime +
				'}';
	}
}
```

### Non-annotated

```
public class TestEntityNoAnnotation
{

	private String someString;

	private LocalDate justDate;
	
	private Integer someInteger;
	
	private BigDecimal currency;
	
	private EnumTypes.Status status;

	private LocalDateTime pointInTime;

	public String getSomeString()
	{
		return someString;
	}

... getters / setters

}
```

### Nested

```
public class TestSelectNested
{
    private String someString;

    private TestSelectNestedOnce once;

    private TestSelectNestedTwice twice;

... getters / setters

}

public class TestSelectNestedTwice
{
	private TestSelectNestedOnce data;

... getters / setters
}

public class TestSelectNestedOnce
{
	private TestEntityNoAnnotation data;

... getters / setters
}

````