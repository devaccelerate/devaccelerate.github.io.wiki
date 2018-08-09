## Exception Handling Overview
To handle exceptions using DevAccelerate Core is very simple. Firstly, you need to create an instance of the **IExceptionManager** type and secondly invoke its **HandleException** method:
``` csharp
try
{
    // Code that can potentially throw an exception
}
catch(Exception ex)
{
    var exceptionManager = DaExceptionManagerFactory.CreateExceptionManager();
    exceptionManager.HandleExpcetion(ex);
}
```