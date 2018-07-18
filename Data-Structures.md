## Data Structures

[Stories](https://github.com/helpinghandsvolunteer/architecture/wiki)


Objects 

1. Volunteer
2. AdminCSR
3. CompanyCSR
4. Nonprofit
5. AdminNonprofit
6. NonprofitEE
7. Event
8. VolunteerRecord
9. Address

Data Structure Detail
_1. Volunteer_
FirstName, MiddleName, LastName
Address - has_one
CompanyCSR - belongs to
Email
Password
Skills - has many
VolunteerRecord - has many

_2. AdminCSR_
FirstName, MiddleName, LastName
Address - has one
CompanyCSR - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

_3. CompanyCSR
Name
Address - has one
Email
Website
AdminCSR - has many

_4. Nonprofit
Name
Address - has one
Email
Website
NonprofitAdmin - has many
NonprofitEE - has many
Event - has many

_5. NonprofitAdmin
FirstName, MiddleName, LastName
Address - has one
Nonprofit - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

_6. NonprofitEE
FirstName, MiddleName, LastName
Address - has one
Nonprofit - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

_7. Event
Skills - has many
Datetime
Address - has_one
Website
Food boolean
Beer boolean
Nonprofit - has one
VolunteerRecord - has many

_8. VolunteerRecord
Event - has one
Volunteer - has one
Datetime
Hours

_9. Address
Owner - Volunteer, AdminCSR, CompanyCSR, Nonprofit, AdminNonprofit, NonprofitEE, Event - belongs to
Address1, 
Address2, 
City, 
State, 
Zip,
Tel
