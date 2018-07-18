# Quality Attributes
## Intent
This section is about summarising the key quality attributes and should answer the following types of questions:

Is there a clear understanding of the quality attributes that the architecture must satisfy?
Are the quality attributes SMART (specific, measurable, achievable, relevant and timely)?
Have quality attributes that are usually taken for granted been explicitly marked as out of scope if they are not needed? (e.g. "user interface elements will only be presented in English" to indicate that multi-language support is not explicitly catered for)
Are any of the quality attributes unrealistic? (e.g. true 24x7 availability is typically very costly to implement inside many organisations)
In addition, if any of the quality attributes are deemed as "architecturally significant" and therefore influence the architecture, why not make a note of them so that you can refer back to them later in the documentation.

## Structure
Simply listing out each of the quality attributes is a good starting point. Examples include:

Performance (e.g. latency and throughput)
Scalability (e.g. data and traffic volumes)
Availability (e.g. uptime, downtime, scheduled maintenance, 24x7, 99.9%, etc)
Security (e.g. authentication, authorisation, data confidentiality, etc)
Extensibility
Flexibility
Auditing
Monitoring and management
Reliability
Failover/disaster recovery targets (e.g. manual vs automatic, how long will this take?)
Business continuity
Interoperability
Legal, compliance and regulatory requirements (e.g. data protection act)
Internationalisation (i18n) and localisation (L10n)
Accessibility
Usability
...
Each quality attribute should be precise, leaving no interpretation to the reader. Examples where this isn't the case include:

"the request must be serviced quickly"
"there should be no overhead"
"as fast as possible"
"as small as possible"
"as many customers as possible"


# Constraints
Intent
Constraints are typically imposed upon you but they aren't necessarily "bad", as reducing the number of available options often makes your job designing software easier. This section allows you to explicitly summarise the constraints that you're working within and the decisions that have already been made for you.

## Structure
As with the quality attributes section, simply listing the known constraints and briefly summarising them will work. Example constraints include:

Time, budget and resources.
Approved technology lists and technology constraints.
Target deployment platform.
Existing systems and integration standards.
Local standards (e.g. development, coding, etc).
Public standards (e.g. HTTP, SOAP, XML, XML Schema, WSDL, etc).
Standard protocols.
Standard message formats.
Size of the software development team.
Skill profile of the software development team.
Nature of the software being built (e.g. tactical or strategic).
Political constraints.
Use of internal intellectual property.
...
If constraints do have an impact, it's worth summarising them (e.g. what they are, why they are being imposed and who is imposing them) and stating how they are significant to your architecture.

# Principles
The principles section allows you to summarise those principles that have been used (or you are using) to design and build the software.

Intent
The purpose of this section is to simply make it explicit which principles you are following. These could have been explicitly asked for by a stakeholder or they could be principles that you (i.e. the software development team) want to adopt and follow.

Structure
If you have an existing set of software development principles (e.g. on a development wiki), by all means simply reference it. Otherwise, list out the principles that you are following and accompany each with a short explanation or link to further information. Example principles include:

Architectural layering strategy.
No business logic in views.
No database access in views.
Use of interfaces.
Always use an ORM.
Dependency injection.
The Hollywood principle (don't call us, we'll call you).
High cohesion, low coupling.
Follow SOLID (Single responsibility principle, Open/closed principle, Liskov substitution principle, Interface segregation principle, Dependency inversion principle).
DRY (don't repeat yourself).
Ensure all components are stateless (e.g. to ease scaling).
Prefer a rich domain model.
Prefer an anaemic domain model.
Always prefer stored procedures.
Never use stored procedures.
Don't reinvent the wheel.
Common approaches for error handling, logging, etc.
Buy rather than build.
...

