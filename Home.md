# XLS2POJO Explained
The **xls2pojo** allows transforming of MS Excel (XLS) rows into Java objects, and the data-structure composition can be manage via simple observer implementation (thanks to Google/Guava EventBus).
# Example Scenario
Given the spreadsheet below, the row from 5 to 20  can be represented by 3 distinct classes: `BusinessUnit`, `Account`, and `Employee`. By looking at the values in column C, the class name mapping is straight forward. For example, if the cell value is "Business Unit" it should be mapped to its logical class, in this case, the `BusinessUnit.java`. The same goes to "Account" and "Employee" rows, they should be mapped to their corresponding class, `Account.java` and `Employee.java` respectively.

![](https://github.com/owenrb/xls2pojo/blob/master/res/img/mapping.png)

### Annotations for the POJO Class

It is a business unit if the value at column "C" is equals to "Business Unit".

    @Row(   // this is the required annotation
    	@Marker(value="Business Unit",  // find this hint
                cell = @Cell("C"))      //    at column "C"
    )
    public class BusinessUnit {
    
     	@Cell("A")  // assign the value in column A to this ID field.
     	private String id;
     
     	@Cell("B") // assign the value in column B to this Name field.
    	private String name;

Multiple markers or hints is also possible.

`@Row({`

// 1st marker -- IF column C == "Account"

`   @Marker(value="Account", cell = @Cell("C")),`

// 2nd marker -- AND IF column A is Numeric (note the regex option is set to true)

`   @Marker(value="(\\d+(?:\\.\\d+)?)", regex=true, cell = @Cell("A"))`
`})`

// THEN it is this class.

    public class Account {
    
    	@Cell("A")
    	private Integer id;
    
    	@Cell("B")
    	private String name;
    	
    	@Cell(value = "D", format="dd-MMM-yyyy")
    	private Date contractStartDate;
    
    	@Cell(value = "E", format="dd-MMM-yyyy")
    	private Date contractEndDate;
    
### Placeholder and Observers


    @Sheet(value = "BO2017",  // the source worksheet name
            // the Java package name where BusinessUnit, Account, and Employee classes are declared
    		scanPackage = "io.owenrbee.xls.xls2pojo.model") 
    public class Placeholder {
    	
    	@Subscribe
    	public void subscribeBusinessUnit(BusinessUnit businessUnit) {
    		
    		// this method will be invoked if a business unit row is detected 		
    	}
    	
    	@Subscribe
    	public void subscribeAccount(Account account) {
    
    		// this method will be invoked if an account row is detected
    	}
    	
    	@Subscribe
    	public void subscribeEmployee(Employee employee) {
    
    		// this method will be invoked if an employee row is detected
    	}
    
### Reading and Parsing the XLS file.

    		Parser parser = new Parser(xlsInputStream);
    		Placeholder result = parser.read(Placeholder.class);

Download the source code for the complete implementation of the test case.