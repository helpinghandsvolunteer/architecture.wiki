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

## HH3:
automates a lot of the bookkeeping overhead of volunteer coordinating like attendance tracking, headcounts, and communications in a single place:

See: [Evently](#evently) in HH2

#HH4:
curate more volunteers for events, so that my spots are filled

See: HH2[Django Wedding](#django-wedding), HH2[Evently](#evently) in HH2

#HH5:
upload event pictures to my posting

<https://fineuploader.com/> *JS* S3, Azure integration. Image previews & sizing.

#HH6:
find volunteer opportunities outside of my immediate community

<https://leafletjs.com/> *JS* JavaScript library for interactive maps

#HH7:
bookmark opportunities I am interested in

tbd - dependent on how we present the list of opportunities. Million list making libraries out there.
<http://t3js.org/examples/todo/> Is one of a million examples of a list maker

#HH8:
find something easily to get my volunteering out of the way

This is a broad UX request

Could be interpreted for strong search capabilities so [Fuzzy Search](#fuzzy)



## Data Structures