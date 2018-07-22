We are deploying a microservice architecture for Helping Hands. The concept, at a high level, is that dedicated functions of our application will be run on their own server instance(s), using API calls to exchange information in discrete asynchronous transactions. Front-end components similarly run as discrete, independent units. 

### Summary
Microservices are how very large websites (Netflix, Amazon, eBay) architect their solutions. Smaller sites in growing companies can benefit from Microservices as well. Making individual services available as an API allows for optimized internal service delivery and page load times since only the needed information is every requested. Troubleshooting specific services is simplified since testing at the API layer can eliminate a root cause in either the front-end or back-end. Developers can be brought up to speed faster by focusing on a single service, and teams can focus on their specialty without needing much coordination beyond API documentation from other teams.

### Advantages
* Easier to continuously deploy code in small, independent teams
* Asynchronous request-driven architecture is optimized for the internet
* Maintain multiple front-end systems that can be maintained separately by different teams
* Faster onboarding of new devs
* Enables people to work in small, focused teams
* Divorce the service from the language - become language/framework agnostic, enables experimentation

### Disadvantages
* More moving parts and underlying server complexity (many instances instead of 1-2 identical ones for load balancing)
* Distributed data
* Server monitoring and testing is even more critical

### Microsoft Azure Service Fabric
Microsoft has a purpose-built [Microservice distributed system challenge](https://azure.microsoft.com/en-us/services/service-fabric/?&OCID=AID719825_SEM_N4jVPaFl&lnkd=Google_Azure_Nonbrand&gclid=EAIaIQobChMIo7_j_vyx3AIVDHp-Ch2X2gXcEAAYAiAAEgIrafD_BwE&dclid=COqniYH9sdwCFYHkZAodnrYAZw) in Azure Service Fabric. Microsoft is able to support continuous deployment, automatic scaling, and simplified rollbacks with this service.

### Proposed Architecture

* Native Mobile App -> API Gateway -> API Services
* Web App -> Front-end Server -> API Services
* Admin UI -> API Services
* Volunteer UI -> API Services
* Nonprofit UI -> API Services

API Services:
* Volunteer Event Query Service - lists volunteer opportunities for authenticated volunteers and allows queries to filter opportunities
* Volunteer Query Service - allows corporate admin users to query by the volunteer, check attendance, see contact information
* Reporting Query Service - allows corporate admin users to query by partner, event, volunteer, and by time period
* Nonprofit Partner Query Service - allows volunteers to query nonprofits by capabilities, needs, ratings, and past volunteer event.
* Payments - process payments for the service
* Billing - process client billing
* Notifications - send desktop and mobile notifications to users
* Volunteer Management Service - allows companies to manage their volunteers' attendance and volunteer options
* Volunteer Self-Service - allows a volunteer to modify their own profile
* Authentication Service - enables authorized visitors permission to poke around & serves up correct data based on the user role 
* Nonprofit Profile Self-Service - enables a non profit to customize how they appear in listings
* Nonprofit Event Creation - interface for front-end engineers to add, edit, and delete new events 
* User Rank - allows nonprofit to rank and report on volunteers and contribute to a ranking on them, uber-style

### Proposed tech
* iOS: React Native
* Android: React Native
* Web: React/Node
* Microservices: Python/Flask or Java with Spring Boot/Jersey/Swagger
* Microservices Database: NoSQL

