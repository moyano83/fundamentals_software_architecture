# Fundamentals of Software Architecture

## Table of contents:

1. [Chapter 1: Introduction](#Chapter1)
2. [Chapter 2: Architectural Thinking](#Chapter2)
3. [Chapter 3: Modularity](#Chapter3)


## Chapter 1: Introduction<a name="Chapter1"></a>

There are eight core expectations placed on a software architect, irrespective of any given role, title, or job description:

    * Make architecture decisions
    * Continually analyze the architecture
    * Keep current with latest trends
    * Ensure compliance with decisions
    * Diverse exposure and experience
    * Have business domain knowledge
    * Possess interpersonal skills
    * Understand and navigate politics

The key to making effective architectural decisions is asking whether the architecture decision is helping to guide teams in making the right 
technical choice or whether the architecture decision makes the technical choice for them.

An architect is expected to continually analyze the architecture and current technology environment and then recommend solutions for improvement.
Without it, most architectures experience elements of structural decay, which occurs when developers make coding or design changes that impact
the required architectural characteristics, such as performance, availability, and scalability.

Ensuring compliance means that the architect is continually verifying that development teams are following the architecture decisions and design 
principles defined, documented, and communicated by the architect. 

An architect is expected to have exposure to multiple and diverse technologies, frameworks, platforms, and environments. An effective software 
architect should be aggressive in seeking out opportunities to gain experience in multiple languages, platforms, and technologies.

Effective software architects understand not only technology but also the business domain of a problem space.


## Chapter 2: Architectural Thinking<a name="Chapter2"></a>

## Architecture Versus Design

An architect is responsible for things like analyzing business requirements to extract and define the architectural characteristics (“-ilities”), 
selecting which architecture patterns and styles would fit the problem domain, and creating components (the building blocks of the system). The 
artifacts created from these activities are then handed off to the development team, which is responsible for creating class diagrams for each 
component, creating user interface screens, and developing and testing source code.In this model the architect is disconnected from the 
development teams, and as such the architecture rarely provides what it was originally set out to do. A tight collaboration between the architect 
and the development team is essential for the success of any software project. 

## Technical Breadth

The kind of information a technologist should value differs with career stages.A large part of the value of an architect is a broad understanding 
of technology and how to use it to solve particular problems. Architects must make decisions that match capabilities to technical constraints, a 
broad understanding of a wide variety of solutions is valuable.

## Analyzing Trade-Offs

Thinking like an architect is all about seeing trade-offs in every solution, technical or otherwise, and analyzing those trade-offs to determine 
what is the best solution.

## Understanding Business Drivers
Thinking like an architect is understanding the business drivers that are required for the success of the system and translating those 
requirements into architecture characeristics. This is a challenging task that requires the architect to have some level of business domain 
knowledge and healthy, collaborative relationships with key business stakeholders. 

## Balancing Architecture and Hands-On Coding

Every architect should code and be able to maintain a certain level of technical depth, without falling for the bottleneck trap. The bottleneck 
trap occurs when the architect has taken ownership of code within the critical path of a project and becomes a bottleneck to the team.
There are several ways to still be hands on and not lose tehcnical depth:

    * Do frequent proof-of-concepts or POCs, whenever possible, the architect should write the best production-quality code they can
    * Tackle some of the technical debt stories stories, freeing the development team up to work on the critical functional user stories
    * Working on bug fixes within an iteration is another way of maintaining hands-on coding while helping the development team as well
    * Leveraging automation by creating simple command-line tools and analyzers to help the development team
    * Do frequent code reviews, doing code reviews has the added benefits of being able to ensure compliance with the architecture and to seek
      out mentoring and coaching opportunities on the team.

## Chapter 3: Modularity<a name="Chapter3"></a>
