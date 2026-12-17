# CS 230 – Operating Platforms

## The Gaming Room: Draw It or Lose It

**Author:** William Valdez Mendez

This portfolio contains my software design document for The Gaming Room and my Module Eight journal reflection.

## Module Eight Journal Reflection

### 1. Who was the client, and what were their software requirements?

The Gaming Room was a client looking to expand its existing Android game, *Draw It or Lose It*, into a web-based application that could run across multiple operating platforms. The game allows teams to compete by guessing drawings during four timed rounds. The client needed software that could manage multiple games, teams, and players, assign unique identifiers, and prevent duplicate names within the appropriate scope. The application also needed to support consistent gameplay across different devices.

### 2. What did I do particularly well in developing this documentation?

I believe I did particularly well in explaining the technical requirements and connecting them to practical software design decisions. I documented how inheritance, encapsulation, the Singleton design pattern, and iterators could help organize the Java application. I also compared Linux, Windows, macOS, and mobile platforms and recommended Ubuntu Server LTS based on its scalability, compatibility, and cost considerations. I explained the limitations of the initial application and identified additional requirements for a production environment.

### 3. What about the design document process was helpful when developing the code?

Working through the design document helped me understand how the different classes were supposed to interact before implementing the code. The UML diagram provided a clear structure for the Entity, Game, Team, Player, and GameService classes. Having this structure made it easier to understand where shared attributes belonged and how to use the Singleton and Iterator patterns to manage objects and prevent duplicate names. It also helped me connect the client's requirements to specific programming decisions.

### 4. What part of my work would I revise, and how would I improve it?

If I could revise one part of my design document, I would expand the system architecture section. Although this section was not required for the project, I would include a diagram showing how web browsers, the Java application server, the database, and other network services communicate. I would also illustrate how game state is synchronized between server instances. This would make the transition from the initial Java application to a distributed web application easier for the development team to understand.

### 5. How did I interpret and implement the user's needs, and why are they important?

I interpreted the client's needs by separating the gameplay requirements from the technical requirements. I addressed the need to organize games, teams, and players through an object-oriented domain model, while unique identifiers and iterator-based name checks supported consistent object management. I also recommended a responsive browser interface and server-controlled game state to support fair and consistent gameplay across devices. These web-based features were recommendations for future development rather than completed functionality in the initial Java application. Considering user needs is important because software must solve the client's actual problems while providing a reliable, accessible, and enjoyable experience for its intended users.

### 6. How did I approach software design, and what strategies would I use in the future?

I approached software design by identifying the client's requirements, analyzing design constraints, reviewing the UML domain model, and applying object-oriented programming principles and appropriate design patterns. I also evaluated operating platforms and considered storage, memory management, networking, and security before making my recommendations. In future projects, I would continue using these strategies while incorporating more detailed architecture diagrams, early client feedback, and iterative testing. I would also prioritize cross-platform compatibility testing, concurrent user testing, and security testing to identify potential problems before deployment.
