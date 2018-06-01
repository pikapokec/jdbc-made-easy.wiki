### Enum
```
public class EnumTypes
{

	public static Status statusFactory(String code)
	{
		if (code == null)
			return null;
		else if (code.equals("0"))
			return Status.OK;
		else if (code.equals("1"))
			return Status.DELETED;
		else if (code.equals("2"))
			return Status.WRONG;
		else
			return Status.UNKNOWN;
	}

	public enum Status 
	{ 
		OK("0","ok"), DELETED("1","deleted"), WRONG("2","wrong"), UNKNOWN("?","don't know") ;

        public String code;
        public String description;

        private Status(String code, String description)
        {
            this.code = code;
            this.description = description;
        }

        @Override
        public String toString()
        {
            return  code + " - " + description;
        }
	};

}
```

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