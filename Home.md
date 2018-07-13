Welcome to the Helping Hands architecture Wiki!

## General Architecture

## Story-Library Mapping

### HH1: 
match volunteer skills to my nonprofit's needs

<http://fusejs.io/> *JS* <span id="fuzzy">Fuzzy Search Library</span>
Zero dependencies. Fast, lightweight searching. 

<http://listjs.com/> *JS* Super lightweight JS list searching library

### HH2:  
event organization tools for events of all sizes so that I can concentrate on the event

<https://github.com/czue/django-wedding-website/> *Django* <span id="django-wedding">Wedding Management System</span>
CTO builds his wedding site for fun. Unit tests ensue. Includes full invitation/RSVP system.

<https://github.com/ericf/open-marriage> *Node/PG* Wedding Management System
Developer builds his wedding site for fun. Another weekend project with ~250 commits with RSVP system.

<https://github.com/wilted-milkshake/Evently> *React/Node/Mongo* <span id="evently">Evently</span>Event planning app
Includes live chat, real-time itinerary update, and a map for planning routes

### HH3:
automates a lot of the bookkeeping overhead of volunteer coordinating like attendance tracking, headcounts, and communications in a single place:

See: [HH2](#hh2) Evently

### HH4:
curate more volunteers for events, so that my spots are filled

See: [HH2](#hh2) Django Wedding, Evently

### HH5:
upload event pictures to my posting

<https://fineuploader.com/> *JS* S3, Azure integration. Image previews & sizing.

### HH6:
find volunteer opportunities outside of my immediate community

<https://leafletjs.com/> *JS* JavaScript library for interactive maps

### HH7:
bookmark opportunities I am interested in

tbd - dependent on how we present the list of opportunities. Million list making libraries out there.
<http://t3js.org/examples/todo/> *JS* is one of a million examples of a list maker

### HH8:
find something easily to get my volunteering out of the way

This is a broad UX request

Could be interpreted as seeking strong search capabilities so [HH1](#hh1) Fuzzy Search

### HH9:
read about the great work other people are doing in my company

I think this is another list library application - we are looking for filtered lists by friend or simply seeing a list of volunteers associated with an opportunity-object

### HH10:
share their experiences as a volunteer

<http://js-socials.com/> is a *JS* jQuery plugin that enables great social sharing
<https://sharingbuttons.io/> is a Javascript-less social sharing that is probably the most performant option

### HH11:
check opportunities from my phone

<https://moffjs.com/> is a *JS* library that is geared towards mobile-first design.

<https://css-tricks.com/snippets/css/complete-guide-grid/> CSS Grid is another option for creating responsive sites that is super performant.

### HH12:
entice more people to become volunteers because I'm not sure if they're aware of such events

I think this is a list application or a social share application for users

### HH13:
measure my individual volunteer impact in comparison with my peers

<http://justgage.com/> *JS* is a cool JS gauge-making library
<https://d3js.org/> *JS* is the complicated grand daddy of data viz

### HH14:
partner with high impact volunteer organizations whose mission aligns with our companies goals

This feels more like an HTML presentation and search challenge.

### HH15:
tracks a company's CSR actions

This is a modified time tracking challenge <https://github.com/LLNL/Task-Time-Tracker> *JS*

### HH16: 
present the value of volunteer activities to my shareholders

See [HH15](hh15) and modify a field(s) for monetary valuation etc and add a tabulation function

### HH17:
automatically told who is and isn't doing their part

There are a lot of attendance tracking libraries, but we need to close the loop and figure out who and how attendance is marked - does the nonprofit track the attendance from a short list of RSVPs? Then we can use our wedding planning apps.

### HH18:
evaluate companies based on their potential to supply the volunteers

I think this is just creating a profile page for each company with some drillable stats on their employee volunteer pool.

### HH19:
network and establish relationships with corporate CSRs and volunteers

The social share and connection buttons might be helpful for creating connections and leveraging other sites.

### HH20:
manage my volunteer efforts from my smartphone

Responsive design and mobile first design out to address this.

Also need authentication and encrypted connections.
<https://strapi.io/> *Node* offers an admin panel, authentication, and connections to authentication providers (fb, goog, twtr)
 
### HH21:
use a system to time track

[HH2](#hh2) Evently or [HH15](#hh15) seems like it would do the trick here but as in HH17 we need to establish how exactly we track time and who is tracking.

### HH22:
see metrics on volunteer reliability

[HH13](#hh13) d3 library for data visualization
Or simply use a list with a numeric rating similar to uber concept

Backend requires tabulation, ratings module

### HH23:

### HH24:

### HH25:

### HH26:

### HH27:

### HH32:

<https://gionkunz.github.io/chartist-js/> *JS* Lightweight charting/graphing library

## Data Structures