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

<hr/>

## Data Structure Detail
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
1. FirstName
1. MiddleName
1. LastName
1. Address - has one
1. CompanyCSR - belongs to
1. Email
1. Password
1. Preferences - has many
1. VolunteerRecord - has many

### 3. CompanyCSR
1. Name
1. Address - has one
1. Email
1. Website
1. AdminCSR - has many

### 4. Nonprofit
1. Name
1. Address - has one
1. Email
1. Website
1. NonprofitAdmin - has many
1. NonprofitEE - has many
1. Event - has many

### 5. NonprofitAdmin
1. FirstName
1. MiddleName
1. LastName
1. Address - has one
1. Nonprofit - belongs to
1. Email
1. Password
1. Preferences - has many
1. VolunteerRecord - has many

### 6. NonprofitEE
1. FirstName, MiddleName, LastName
1. Address - has one
1. Nonprofit - belongs to
1. Email
1. Password
1. Preferences - has many
1. VolunteerRecord - has many

### 7. Event
1. Skills - has many
1. Datetime
1. Address - has_one
1. Website
1. Food boolean
1. Beer boolean
1. Nonprofit - has one
1. VolunteerRecord - has many

### 8. VolunteerRecord
1. Event - has one
1. Volunteer - has one
1. Datetime
1. Hours

### 9. Address
1. Owner - Volunteer, AdminCSR, CompanyCSR, Nonprofit, AdminNonprofit, NonprofitEE
1. Event - belongs to
1. Address1, 
1. Address2, 
1. City, 
1. State, 
1. Zip,
1. Tel
