The Onion Architecture is a design choice to provide a way to build applications in perspective of better testability, maintainability, and dependability. Although there are multiple models for the onion architecture, the concept is similar. I define 4 layers (but some models define more or less):

1. Domain Layer or Business Logic Layer
1. Repository or Database Layer
1. Services Layer
1. UI Layer

The first two layers are the innermost layers whereas the last layer is the outer most layer. The service layer is used to communicate between the UI layer and the database layer. The onion architecture dictates that inner layers should not know about outer layers. There is a one-directional communication. Taking the [Client-Server Architecture](https://github.com/caveofjulian/GremmerGC/wiki/Sockets-and-the-Client-Server-Architecture) as well as the principles of the Onion Architecture into consideration, we must define multiple projects in our solution to ensure independency of the business logic as well as multiple solutions to define the difference between the server and the client.

The two solutions are simply named Client and Server. The client consists of at least the project Presentation(containing the outer most layers for UI). Client logic, however, could be implemented in a new solution. The Server contains at least one solution to define business logic. We could, however, implement more projects, or even solutions whenever we notice clear differences between parts.

Related Material:
* [Understanding Onion Architecture](https://www.codeguru.com/csharp/csharp/cs_misc/designtechniques/understanding-onion-architecture.html) (Read)
* [How to apply the Onion Architecture](https://www.youtube.com/watch?v=srSNOKZds48) (16 Minute Video)