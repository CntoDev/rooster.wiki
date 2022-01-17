Here is how you can setup the environment to contribute.

## Prerequisites

1. Docker (for Desktop or native)
1. .NET 5 SDK
1. Visual Studio Code
1. Powershell 7+

## Install Postgres

`docker run --name dev-postgres -p 5432:5432 -e POSTGRES_PASSWORD=cnto_dev -d postgres`

Of course, you can put any password you want (POSTGRES_PASSWORD environment variable).

## Install RabbitMQ

`docker run --name roster_message_broker -p 5672:5672 -p 15672:15672 -d masstransit/rabbitmq`

## Create identity database

Using tool like pgAdmin4 connect to your PostgreSQL server and create a new database called `identity`.

## Create roster database

Using tool like pgAdmin4 connect to your PostgreSQL server and create a new database called `roster`.

## Build project

Open powershell, go to root folder of Roster.Web project and build a project with `dotnet build`.

## Deploy tables into database

In powershell (root folder of Web project) type `dotnet ef database update`. If you don't have Entity Framework Tools installed check out this [guide](https://docs.microsoft.com/en-us/ef/core/cli/dotnet#installing-the-tools).

1. Once for identity db context `dotnet ef database update --context ApplicationDbContext`.
1. Once for roster db context `dotnet ef database update --context RosterDbContext`.
1. Once for process (saga) db context `dotnet ef database update --context ProcessDbContext`.

### Troubleshooting

At one point of updating `RosterDbContext` you might get `pgsql.PostgresException (0x80004005): 2BP01: cannot drop sequence "RankId" because other objects depend on it`. Open the pgadmin tool and run command `alter table "Ranks" alter column "Id" drop default;` in the `Roster` database.

## Start the application

Type `dotnet run` and hopefully your server will start. Monitor the console for any potential issues. Also, log file named roster-log-*.txt should give you more details on any problems. Application is using [Serilog](https://serilog.net/) for logging.