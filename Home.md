Welcome to the Dependency-Injection-Beginner-to-Advance wiki!


Beginner-Level Example:
Suppose we have a simple application that requires an instance of a Logger class to log messages. We can use dependency injection to provide the Logger instance to the classes that need it. Here's how you can achieve this in C#:

Define the Logger class:

public class Logger
{
    public void Log(string message)
    {
        Console.WriteLine($"Logging: {message}");
    }
}
Create a class that depends on the Logger:

public class MyClass
{
    private readonly Logger _logger;

    public MyClass(Logger logger)
    {
        _logger = logger;
    }

    public void DoSomething()
    {
        _logger.Log("Doing something...");
    }
}
Configure dependency injection in your application entry point (e.g., Main method):

public class Program
{
    public static void Main(string[] args)
    {
        var logger = new Logger();  // Create an instance of Logger
        var myClass = new MyClass(logger);  // Inject Logger into MyClass

        myClass.DoSomething();  // Use MyClass with injected Logger
    }
}
In this example, we manually create an instance of the Logger class and pass it to the MyClass constructor, establishing the dependency relationship. By using dependency injection, MyClass doesn't need to be aware of how the Logger is created; it only relies on the provided instance.

Intermediate-Level Example:
Now, let's introduce a simple inversion of control (IoC) container to manage the dependencies automatically. We'll use the popular NuGet package called "Microsoft.Extensions.DependencyInjection" to accomplish this:

Install the "Microsoft.Extensions.DependencyInjection" NuGet package.

Update the entry point to use the IoC container:


using Microsoft.Extensions.DependencyInjection;

public class Program
{
    public static void Main(string[] args)
    {
        var serviceProvider = new ServiceCollection()
            .AddSingleton<Logger>()  // Register Logger as a singleton
            .AddTransient<MyClass>()  // Register MyClass with transient lifetime
            .BuildServiceProvider();

        var myClass = serviceProvider.GetRequiredService<MyClass>();

        myClass.DoSomething();
    }
}
In this example, we use the ServiceCollection class to configure the dependencies. We register the Logger class as a singleton (one instance shared throughout the application) and MyClass as a transient (a new instance created every time it's requested). The IoC container resolves the dependencies and provides the necessary instances automatically.

Advanced-Level Example:
For more advanced scenarios, we can utilize constructor injection, interface-based programming, and configuration-driven injection. Here's an example that combines these concepts:

Define an interface and its implementation:

public interface IDataProvider
{
    string GetData();
}

public class DatabaseDataProvider : IDataProvider
{
    private readonly string _connectionString;

    public DatabaseDataProvider(string connectionString)
    {
        _connectionString = connectionString;
    }

    public string GetData()
    {
        // Retrieve data from the database using the connection string
        return "Data from the database";
    }
}
Configure the dependencies using a configuration file (e.g., JSON):

{
  "DataProviderSettings": {
    "ConnectionString": "your_database_connection_string"
  }
}
Update the entry point to use constructor injection and configuration:

using Microsoft.Extensions.Configuration;

public class Program
{
    public static void Main(string[] args)
    {
        var configuration = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json")
            .Build();

        var serviceProvider = new ServiceCollection()
            .AddSingleton<IDataProvider>(sp =>
            {
                var connectionString = configuration["DataProviderSettings:ConnectionString"];
                return new DatabaseDataProvider(connectionString);
            })
            .AddTransient<MyClass>()
            .BuildServiceProvider();

        var myClass = serviceProvider.GetRequiredService<MyClass>();

        myClass.DoSomething();
    }
}
In this advanced example, we introduce an interface IDataProvider and its implementation DatabaseDataProvider. The connection string required by DatabaseDataProvider is retrieved from a configuration file using IConfiguration. The IoC container injects the appropriate dependencies, including the resolved connection string, into the classes that need them.

These examples provide a progression from beginner to advanced usage of dependency injection in C#. You can explore more complex scenarios, such as property injection, multiple implementations of an interface, and custom lifetime management, as you gain more experience with dependency injection.






