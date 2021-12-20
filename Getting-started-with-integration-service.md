So, you want to create a new service that is integrated with Roster? Look no further, we'll show you how.

Prerequisites:
* .NET 6 SDK installed
* Visual Studio Code

Create a new worker service using powershell:
`dotnet new worker -o <name of your service>`.

Add following nuget packages using `dotnet add package <name of the package>`. Remember to be in the same folder as your service project file.

```
   [net6.0]:
   Top-level Package                   Requested   Resolved
   > MassTransit                       7.3.0       7.3.0
   > MassTransit.AspNetCore            7.3.0       7.3.0
   > MassTransit.RabbitMQ              7.3.0       7.3.0
   > Microsoft.Extensions.Hosting      6.0.0       6.0.0
   > Serilog                           2.10.0      2.10.0
   > Serilog.AspNetCore                4.1.0       4.1.0
   > Serilog.Sinks.Console             4.0.1       4.0.1
```

Add reference to `Roster.Core.Events` project using `dotnet add reference <path to Roster.Core.Events.csproj>`. **Use relative paths**. This assumes you'll push your code in the same repository as other parts of the Roster.

Connect your service to MassTransit and RabbitMQ in `Program.cs`.

```
Microsoft.Extensions.Hosting.IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        // services.AddHostedService<Worker>();

        services.AddMassTransit(x =>
        {
            x.AddDelayedMessageScheduler();

            x.UsingRabbitMq((context, configurator) =>
            {
                configurator.UseDelayedMessageScheduler();

                configurator.Host("localhost", "/", h =>
                {
                    h.Username("guest");
                    h.Password("guest");
                });

                configurator.ConfigureEndpoints(context);
            });

            // Add consumers & sagas here
            x.AddConsumer<SampleConsumer>();            
        });

        services.AddMassTransitHostedService();
    })
    .UseSerilog()
    .Build();
```

Create consumer(s) that listen to events you care about.

```

    public class SampleConsumer : IConsumer<AutomaticDischargeToggled>
    {
        readonly ILogger<SampleConsumer> _logger;

        public SampleConsumer(ILogger<SampleConsumer> logger)
        {
            _logger = logger;    
        }

        public Task Consume(ConsumeContext<AutomaticDischargeToggled> context)
        {
            _logger.LogInformation("Consuming event {@event}", context.Message);
            return Task.CompletedTask;
        }
    }
```

For working example see [here](https://github.com/CntoDev/level-up/blob/develop/roster/examples/IntegrationService/Program.cs).