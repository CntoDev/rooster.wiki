![Rooster](https://i.imgur.com/BuP2qWsb.jpg)

Welcome to Rooster project!

This Wiki has been written for project maintainers, ie. you. This wiki assumes you have basic knowledge of object oriented concepts and some basic knowledge of C#. Entire Rooster has been written in C# using .NET SDK 6. Rooster is deployed as Docker container so basic understanding of Docker is necessary. 

# A life of domain event

Rooster is a collection of microservices that run together in an [event driven system](https://docs.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven). Microservices communicate using [RabbitMq](https://www.rabbitmq.com/) message bus. Since C# has a great library for event-driven architecture, all microservices are using [MassTransit](https://masstransit-project.com/) framework to communicate with other parts and **with itself** by sending [Domain events](https://martinfowler.com/eaaDev/DomainEvent.html). 

Consider a domain event as a fact of some change that happened in the system which is interesting to us and other microservices. One example is, once interviewer conducts an interview with an applicant, interviewer accepts the applicant's application to join CNTO. Once the UI button gets clicked, system emits an event called `ApplicationFormAccepted`. All events are simple classes implementing `IEvent` interface and are usually implemented as C# records (new feature in C# 9). 

```
    public record ApplicationFormAccepted : IEvent
    {
        public ApplicationFormAccepted(string nickname,
                                       DateTime dateOfBirth,
                                       string email,
                                       string biNickname,
                                       string steamId,
                                       string gmail,
                                       string githubNickname,
                                       string discordId,
                                       string teamspeakId) 
        {
            Nickname = nickname;
            DateOfBirth = dateOfBirth;
            Email = email;
            BiNickname = biNickname;
            SteamId = steamId;
            Gmail = gmail;
            GithubNickname = githubNickname;
            DiscordId = discordId;
            TeamspeakId = teamspeakId;            
        }

        public string Nickname { get; }

        public DateTime DateOfBirth { get; }

        public string Email { get; }

        public string BiNickname { get; }

        public string SteamId { get; }

        public string Gmail { get; }

        public string GithubNickname { get; }

        public string DiscordId { get; }

        public string TeamspeakId { get; }
    }
```

# Enter domain Aggregate
Event itself is _published_ on the event bus from **domain layer** of the application - **Roster.Core**. In our example, `ApplicationFormSubmitted` event is published from domain class `ApplicationForm` using method `Accept`.

```
        internal void Accept()
        {
            if (Processed)
                return;

            Accepted = true;
            Publish(BuildEvent(this));
        }

        public static ApplicationFormAccepted BuildEvent(ApplicationForm applicationForm)
        {
            return new ApplicationFormAccepted(
                applicationForm.Nickname.Nickname,
                applicationForm.DateOfBirth,
                applicationForm.Email.Email,
                applicationForm.BiNickname,
                applicationForm.SteamId,
                applicationForm.Gmail?.Email,
                applicationForm.GithubNickname,
                applicationForm.DiscordId?.Id,
                applicationForm.TeamspeakId
            );
        }
```

`ApplicationForm` class is an aggregate root inheriting `AggregateRoot` abstract class. Aggregate root is a concept of group of entity and value objects tied together in one cluster of behavior that guarantees atomic transactional consistency at all times. Each aggregate has a **aggregate root** class that is controlling all changes to that aggregate. All references to other types (classes or value objects) inside the aggregate are strictly forbidden for other parts of the system. You can read more about concept of aggregates [here](https://martinfowler.com/bliki/DDD_Aggregate.html).

# Connecting the pieces in application service
Once a domain class publishes a domain event, application service layer is responsible for dispatching it to event bus. In our example, that work is done inside `ApplicationFormService` class.

```
        public void AcceptApplicationForm(MemberNickname nickname)
        {
            ApplicationForm applicationForm = _storage.Find(nickname);
            applicationForm.Accept();
            _storage.Save();
            _eventStore.Publish(applicationForm.Events());
        }
```

Basically, the above code is fetching application form from some database abstraction (`_storage`) and calling `Accept` method on it. Once `ApplicationForm` aggregate is done with it's work (accepting itself), the object itself is saved back to the database with `_storage.Save()` and then all events inside `applicationForm` are published to the event bus using `_eventStore.Publish()` method. 

Event bus implementation and implementation of database (storage) is being injected into `ApplicationFormService` class using .NET built-in dependency injection container through the constructor of `ApplicationFormService`.

```
        public ApplicationFormService(IQuerySource querySource,
                                      IStorage<ApplicationForm> storage,
                                      IEventStore eventStore,
                                      IDiscordValidationService discordValidator)
        {
            _querySource = querySource;
            _storage = storage;
            _eventStore = eventStore;
            _discordFactory = new DiscordIdFactory(discordValidator);
        }
```

# A new life - consumers
So, what happens now with our event? It gets published to Rabbit MQ event bus and once it is there, it gets **consumed** by other services. In our example, it is being consumed by the same service that is publishing it, but it can be consumed by any other microservice in the same way. Consumer of this event is called `MemberCreationConsumer`. Since Roster uses MassTransit framework, all consumers need to implement `IConsumer` generic interface, so in our example it looks like this:

```
    public class MemberCreationConsumer : IConsumer<ApplicationFormAccepted>
    {
        private readonly MemberService _service;
        public MemberCreationConsumer(MemberService service)
        {
            _service = service;
        }

        public Task Consume(ConsumeContext<ApplicationFormAccepted> context)
        {
            var message = context.Message;
            _service.AcceptMember(message);
            return Task.CompletedTask;
        }
    }
```

Consumer is basically unwrapping the event (message) and sending contents of it to completely different application service - `MemberService`. This service is responsible for accepting members. Here, a different aggregate of the application (Member aggregate) is activated and used to create a new member.

```
        public void AcceptMember(ApplicationFormAccepted message)
        {
            Member member = Member.Accept(message);
            _memberStorage.Add(member);
            _memberStorage.Save();
            _eventStore.Publish(member.Events());
        }
```

Here you can see lifecycle being repeated. Once an aggregate root `Member` gets created, it's saved to storage (database) and again, events that are result of given operation are published to the event bus. That enables chaining different operations together without coupling them into one giant blob of references.

# Domain Driven Design approach
This approach of splitting work between conceptually sound and understood parts of the system, using ubiquitous language that all parties in the development (engineers, stakeholders, product managers etc) understand is called **Domain Driven Design**. If you're interested to know more about it, we recommend reading highly rated book by Eric Evans [Domain-Driven Design: Tackling Complexity in the Heart of Software](https://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215). A small but informative introduction by the author is available on [Youtube](https://www.youtube.com/watch?v=pMuiVlnGqjk).