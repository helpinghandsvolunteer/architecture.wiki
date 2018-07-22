Welcome to the Helping Hands architecture Wiki!

* [Read Me](https://github.com/helpinghandsvolunteer/architecture)
* [Data Structures](https://github.com/helpinghandsvolunteer/architecture/wiki/Data-Structures)
* [Image Processsing](https://github.com/helpinghandsvolunteer/architecture/wiki/Photos-and-Images)
* [Messaging](https://github.com/helpinghandsvolunteer/architecture/wiki/Chat-and-Messaging-Functionality)
* [Microservices](https://github.com/helpinghandsvolunteer/architecture/wiki/Microservices)

Helping Hands Guidebook
1. [Context](Context)
2. [Functional Overview](Functional-Overview)
3. [Quality Principles](Quality-and-Principles)
6. [Software Architecture](Software-Architecture)
7. [Code](Code)
8. [Data](Data)
9. [Infrastructure Architecture](Infrastructure-Architecture)
10. [Deployment](Deployment)
11. [Development Environment](Development-Environment)
12. [Operation and Support](Operation-and-Support)
13. [Decision Log](Decision-Log)

## Story-Library Mapping

### HH1: 
> match volunteer skills to my nonprofit's needs

<http://fusejs.io/> *JS* <span id="fuzzy">Fuzzy Search Library</span>
Zero dependencies. Fast, lightweight searching. 

<http://listjs.com/> *JS* Super lightweight JS list searching library

### HH2:  
> event organization tools for events of all sizes so that I can concentrate on the event

<https://github.com/czue/django-wedding-website/> *Django* <span id="django-wedding">Wedding Management System</span>
CTO builds his wedding site for fun. Unit tests ensue. Includes full invitation/RSVP system.

<https://github.com/ericf/open-marriage> *Node/PG* Wedding Management System
Developer builds his wedding site for fun. Another weekend project with ~250 commits with RSVP system.

<https://github.com/wilted-milkshake/Evently> *React/Node/Mongo* <span id="evently">Evently</span>Event planning app
Includes live chat, real-time itinerary update, and a map for planning routes

### HH3:
> automates a lot of the bookkeeping overhead of volunteer coordinating like attendance tracking, headcounts, and communications in a single place:

See: [HH2](#hh2) Evently

### HH4:
> curate more volunteers for events, so that my spots are filled

See: [HH2](#hh2) Django Wedding, Evently

### HH5:
> upload event pictures to my posting

<https://fineuploader.com/> *JS* S3, Azure integration. Image previews & sizing.

### HH6:
> find volunteer opportunities outside of my immediate community

<https://https://www.esri.com/en-us/home/> There is only one option for mapping and spatial representation: **ESRI**

### HH7:
> bookmark opportunities I am interested in

tbd - dependent on how we present the list of opportunities. Million list making libraries out there.
<http://t3js.org/examples/todo/> *JS* is one of a million examples of a list maker

### HH8:
> find something easily to get my volunteering out of the way

This is a broad UX request

Could be interpreted as seeking strong search capabilities so [HH1](#hh1) Fuzzy Search

### HH9:
> read about the great work other people are doing in my company

I think this is another list library application - we are looking for filtered lists by friend or simply seeing a list of volunteers associated with an opportunity-object

### HH10:
> share their experiences as a volunteer

<http://js-socials.com/> is a *JS* jQuery plugin that enables great social sharing
<https://sharingbuttons.io/> is a Javascript-less social sharing that is probably the most performant option

### HH11:
> check opportunities from my phone

<https://moffjs.com/> is a *JS* library that is geared towards mobile-first design.

<https://css-tricks.com/snippets/css/complete-guide-grid/> CSS Grid is another option for creating responsive sites that is super performant.

### HH12:
> entice more people to become volunteers because I'm not sure if they're aware of such events

I think this is a list application or a social share application for users

### HH13:
> measure my individual volunteer impact in comparison with my peers

<http://justgage.com/> *JS* is a cool JS gauge-making library
<https://d3js.org/> *JS* is the complicated grand daddy of data viz

### HH14:
> partner with high impact volunteer organizations whose mission aligns with our companies goals

This feels more like an HTML presentation and search challenge.

### HH15:
> tracks a company's CSR actions

This is a modified time tracking challenge <https://github.com/LLNL/Task-Time-Tracker> *JS*

### HH16: 
> present the value of volunteer activities to my shareholders

See [HH15](hh15) and modify a field(s) for monetary valuation etc and add a tabulation function

### HH17:
> automatically told who is and isn't doing their part

There are a lot of attendance tracking libraries, but we need to close the loop and figure out who and how attendance is marked - does the nonprofit track the attendance from a short list of RSVPs? Then we can use our wedding planning apps.

### HH18:
> evaluate companies based on their potential to supply the volunteers

I think this is just creating a profile page for each company with some drillable stats on their employee volunteer pool.

### HH19:
> network and establish relationships with corporate CSRs and volunteers

The social share and connection buttons might be helpful for creating connections and leveraging other sites.

### HH20:
> manage my volunteer efforts from my smartphone

Responsive design and mobile first design out to address this.

Also need authentication and encrypted connections.
<https://strapi.io/> *Node* offers an admin panel, authentication, and connections to authentication providers (fb, goog, twtr)
 
### HH21:
> use a system to time track

[HH2](#hh2) Evently or [HH15](#hh15) seems like it would do the trick here but as in HH17 we need to establish how exactly we track time and who is tracking.

### HH22:
> see metrics on volunteer reliability

[HH13](#hh13) d3 library for data visualization
Or simply use a list with a numeric rating similar to uber concept

Backend requires tabulation, ratings module

### HH23:
> find opportunities to work with my hands

List ought to have some skill requirement indicators
<https://icons8.com/icon/440/library> for free icons

Search / filter functionality

### HH24:
> assign events to my guys

This is more of a database type issue with a UI component - need to have "owners" that can connect volunteer-employees with opportunities... do we want to give employers that power in the system, and would they ever be this way in real life? 

### HH25:
> the volunteer opportunity assigned to me to be planned out logistically

This is back to event planning libraries, [HH2](#hh2) Evently or [HH15](#hh15), with a UI component indicating perhaps meals, locations, maps, transport, time and date

### HH26:
> tell other people in my company about volunteer opportunities

Social share buttons would work through Fb, Twtr, etc. [HH10](#hh10)

Not sure if we want an internal posting/sharing mechanism (prob not for MVP) 

### HH27:
> time to be recorded automatically 

Time tracker with the same issue of [HH15](#hh15) - who is recording the time?

### HH28:
> nominate charities

Need a GUI for adding charities to the database.
Eventually would be key to have a lookup function / integrated search engine 
[DuckDuckGo POST URL for imperfect search results](https://stackoverflow.com/questions/37012469/duckduckgo-api-getting-search-results)

### HH29:
> find an outdoor adventure

Back to icons [HH23](#hh23) in search results for quick lookup or search by keyword

### HH30:
> someone to assign the event to me

[HH24](#hh24) again. We can assign CSRs as "admin" to assign roles and opportunities to staff.

### HH31:
> see where my company's volunteer efforts stack up

Data Viz charts and d3 library for graphical comparisons. 
<https://gionkunz.github.io/chartist-js/> *JS* Lightweight charting/graphing library

### HH32:
> speak at events and promote social volunteerism

Not really an in-app thing. We can offer social tools for sharing such as [this toolkit](https://github.com/darklow/social-share-kit)

### HH33: 
> score  participants and see their records

[Mozaik](https://github.com/plouc/mozaik) is a React library that consists of different dashboard components

### HH34: 
> get contact info & email for donation

[Formsy](https://github.com/formsy/formsy-react/) is a React component library that provides forms with field validation baked in.

For emailing volunteers en masse, [Mailgun](https://www.mailgun.com/) has a great API and tracking information.

### HH35:
> high contrast palette for accessibility

The [libaries and test assets here](https://github.com/brunopulis/awesome-a11y/blob/master/topics/validators.md) provide color blindness testing and accessibility help.

### HH36:
> good online help resources (for our users)

[Spectacle](https://github.com/FormidableLabs/spectacle) is a React-based presentation software that allows for easy sharing of presentations to visitors.

This [React modal component](https://github.com/yjose/reactjs-popup) allows for modals to appear for floating contextual help.

This React modal [Rodal](http://chenjiahan.github.io/rodal/) provides animations with modals.

### HH37:
> share adventures on social media

Here is a collection of [social sharing components](https://github.com/darklow/social-share-kit)

[React-social-sharing](https://www.npmjs.com/package/react-social-sharing) has precanned React components that serve as custom social network buttons.

The [React Photo Gallery](https://github.com/neptunian/react-photo-gallery) provides great image UX.

### HH38: 
> Simple sign on process

Microsoft Azure includes authentication with [Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-auth-aad)

[Grommet](https://github.com/grommet/grommet) is a React library that has a number of sign on components for the UI.

### HH39:
> filter opportunities by area

This requires an integration with the ESRI mapping and spatial orientation component in [HH6](#hh6).

### HH40: 
> see if lunch will be provided

Simple icons can indicate this in a visual list, or search libraries can provide this when filtering volunteer opportunities.
