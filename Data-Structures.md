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
1. Volunteer_
1.1. FirstName 
1.2. MiddleName
1.3. LastName
1.4. Address - has_one
1.5. CompanyCSR - belongs to
1.6. Email
1.7. Password
1.8. Skills - has many
1.9. VolunteerRecord - has many

2. AdminCSR_
2.1. FirstName
2.2. MiddleName
2.3. LastName
2.4. Address - has one
2.5. CompanyCSR - belongs to
2.6. Email
2.7. Password
2.8. Preferences - has many
2.9. VolunteerRecord - has many

3. CompanyCSR
Name
Address - has one
Email
Website
AdminCSR - has many

4. Nonprofit
Name
Address - has one
Email
Website
NonprofitAdmin - has many
NonprofitEE - has many
Event - has many

5. NonprofitAdmin
FirstName, MiddleName, LastName
Address - has one
Nonprofit - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

6. NonprofitEE
FirstName, MiddleName, LastName
Address - has one
Nonprofit - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

7. Event
Skills - has many
Datetime
Address - has_one
Website
Food boolean
Beer boolean
Nonprofit - has one
VolunteerRecord - has many

8. VolunteerRecord
Event - has one
Volunteer - has one
Datetime
Hours

9. Address
1. 1. Owner - Volunteer, AdminCSR, CompanyCSR, Nonprofit, AdminNonprofit, NonprofitEE, Event - belongs to
1. 1. Address1, 
1. 1. Address2, 
1. 1. City, 
1. 1. State, 
1. 1. Zip,
1. 1. Tel
