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
### 1. Volunteer
1. FirstName 
2. MiddleName
3. LastName
4. Address - has_one
5. CompanyCSR - belongs to
6. Email
1. Password
1. Skills - has many
1. VolunteerRecord - has many

### 2. AdminCSR
FirstName
MiddleName
LastName
Address - has one
CompanyCSR - belongs to
Email
Password
Preferences - has many
VolunteerRecord - has many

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
Owner - Volunteer, AdminCSR, CompanyCSR, Nonprofit, AdminNonprofit, NonprofitEE, Event - belongs to
Address1, 
Address2, 
City, 
State, 
Zip,
Tel
