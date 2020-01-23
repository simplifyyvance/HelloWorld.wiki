# Website Functional Documentation

## Table of Contents

[Account](#account)
[Location](#location)
[People](#people)
<br>
## Account

### Overview

The account is the highest level of data in the system. An account can have one or more locations.

#### Fields

**Account Name:** The name of this account, Example: Acme Apartment Investment Group
**Account Address:** The full mailing address for this account: 123 Main St, Kansas City, MO  64108
**Contact Email:** The email address of the primary contact for this account. Example: owner@acmeaptinvestmentgroup.com
**Grace Period:**  ?????
**Payment Day of Month:**  ??????
<br>
## Location

### Overview

A location is the property. This can be an entire apartment complex, part of an apartment complex (sections of the same complex can often have different owners or financial mappings), or even a single house.

#### Fields

**Location Name:** This is the name of the location. It is often the name of the complex, but could be further defined to a specific section. Example: Acme Apartments Phase II
**Main Contact Email:** The email address of the primary contact for this location. Example: sitemanager@acmeapartments.com
**Office Phone:** The phone number for the physical office at this location, Exmple: 913-555-1212
**Office Fax:** The fax number for the physical office at this location, Exmple: 913-555-1212
**Simplifyy Phone Number:** The phone number of the Simplifyy leasing team for this location
**Street Address:** The street address of the physical location. Example: 123 Main St.
**State:** The state where the physical location exists. Example: MO
**City:** The city where the physical location exists. Example: Kansas City
**Zip Code:** The state where the physical location exists. Example: 64108
**Domain for Public Site:** The public facing website for this location. Example: http://acmeapartmentbuilding.com
**Marketing Image for Website:** This is an uploaded image that represents the location. It is frequently the logo.
**Images for Community Gallery:** These are uploaded images that showcase the location
<br>
## People

### Overview

People for a location can be anyone from the public that might interact with the location. The primary types of people are Contacts, Prospects, Past Residents, Residents. Example: John Doe
People can move from one type to another. For instance a contact could be qualied and then become a prospect. If they move into a unit then they become a Resident. After leaving the unit, they would become a Past Resident. The could theoretically become a prospect again if the are considering moving in again. A renter at one location could be a prospect at another location owned by the same account. ??????? Is this true and how do we handle it.

#### Contact Fields

**Name:** The name of this person. Example: John Doe
**Email:** The email address of this person. Example: [jdoe@imarenter.com](mailto:jdoe@imarenter.com)
**Phone:** The phone number of this person. Example: 913-555-1212

#### Prospect Fields

***All Contact Fields***
**Tags:** Tags are ways or organizing different elements of the app. In this case a tag might denote the "prospect quality." Example: 5 Star
**Location:** The city/are where the person is a prospect. Example: Kansas City, MO
**Message:** Messages are how Simplifyy and the prospect communicate. A message might encourage a visit or send a lease agreement. Example: Lease [lease] ????
**Move In Date:** The date the prospect is scheduled to begin leasing the unit. This is created in the Move In form. Example: 4/12/2020
**Move In:** Clicking on the Move In button prompts the user to enter information pertinent to their move in on the Move In Form. Example: Move In Fields [move-in-fields]
**Prospect Notes:** Information about the prospect that would be helpful in finding them an apartment. Example: Prospect Note Fields [prospect-note-fields]
**Leases:** ?????
**Send Lease: T**his opens a form that will pre-populate a PDF of the lease agreement. Example: Lease Set Up [lease-set-up-fields]
<br>
#### Prospect Note Fields

**Prospected Move-In Date:** The date the prospect is hoping to move in to the apartment. ExampleL 4/12/2020
**How Did They Hear About Us?:** This tells us how prospects are learning about our locations. Example: website
**Price Range:** The amount the prospect is hoping to spend each month on rent. Example: $500-$700
**Preferrred Number of Bedrooms:** The number of bedrooms the prospect is looking for. Example: 3
**Number of Occupants.** The number of people that will be living with the prospect. ??????  Does this include children? What about others that pay rent in same unit? Example: ????? 2 Adults, 4 Children
**Will the Prospect Have Pets:** Does the prospect or any of the other occupants plan on having pets in this unit. Example: ???? 1 Large Dog, 1 Small Dog, 2 Cats
**Reason for Moving:** Why is this prospect moving from their current location. Example: Rent was too high
**Preferred Language:** The preferred communication language of the prospect if not English. Example: Spanish
<br>
#### Move In Fields

??????? I need to understand if the address is where the prospect is moving to or where they live now
<br>
#### Lease Set Up Fields\*\*\*\*