PART ONE: Database Model

Database Size:
The initial database size was approximately 5 tuples for user accounts in order to perform tests. The database size increases/decreases based on the number of users registered on the website. The news feed table changes based on the insertions or deletions of a backend user.
The number of records, in regards to users and pieces of media, will be small at the beginning but gradually increase as the popularity of the website grows. For the regions, it will be a fixed number that represents the residential information about New Jersey. However, the approach we used for one state can be applied to another one.

Types & Average Number of Searches:
Users, for now, can filter articles by tag(s). This feature can be enhanced by adding several other filters such as for lot (media type), keywords from link overview, article number, and by region. 


PART TWO: Normalization

-Table 1
ACCOUNT 
eMail
password
fname
fname
county
city
zip_code

This table is not in BCNF because of data redundancy, a deletion anomaly, and its form is only in 1NF. The table does satisfy these 4 requirements of 1NF: each column has atomic values, the values under each attribute are of the same type, the column names are unique, and the order of values doesn’t matter. The first issue to address is data redundancy. The attributes county, city, and zip_code can add repetition of similar data in multiple places and also cause anomalies. A deletion anomaly can occur if we have a user whose county is unique. For example, say the database contains one individual from Mercer County. If the user decides to delete his/her account, then that would cause a deletion in not only the user’s account credentials but also his/her residential information that has not been saved in any other table. And so, we would accidentally lose a related dataset in the process of deleting another dataset. To fix the anomaly, we create another table where only the residential information is stored (as shown in the next bullet point).

-RESIDENCE (the table as a result of the normalization of ACCOUNT): 
user_id
county
city
zip_code

-ACCOUNT (the modified table after normalization of ACCOUNT): 
user_id
eMail
password
fname
fname

-ACCOUNT (normalized)
user_id
eMail
password
fname
lname
The table is now in BCNF because there is no data redundancy, partial dependencies have been removed by creating another table, and transitive dependencies do not exist as the attributes depend on the composite key (user_id + eMail) can uniquely identify any row of the USER table.
FUNCTIONAL DEPENDENCIES:
user_id eMail → password, create_date, fname, lname

-RESIDENCE (after and from part 1) (normalized)
user_id
county
city
zip_code
The table is in BCNF because there is no data redundancy, partial dependencies do not exist as all the attributes are dependent on the primary key, and transitive dependencies do not exist as the attributes depend on the primary key (user_id) can uniquely identify any row of the Residence table.
FUNCTIONAL DEPENDENCIES:
user_id → county, city, zip_code

Table 2:
PREFERENCES
user_id
notifications
pref_regions
This table is in BCNF because all attributes depend on the primary key, which leaves no room for any non-prime key to depend on another non-prime key.
FUNCTIONAL DEPENDENCIES:
user_id → notification, pref_region

Table 3
NEWSFEED
media_id
link
media_type
topic
link_overview
This table is in BCNF because all attributes depend on the composite primary key of media_id and link. The attribute media_id would increment every time a new piece of media, an article, video, or image, is uploaded. So, each piece of media has a unique identification number and a link that will allow for an easy retrieval process. 
FUNCTIONAL DEPENDENCIES:
media_id, link → media_type, link, topic, link_overview

PART THREE: Views
To ensure the security of information from unauthorized users, we will be using query authorization statements, GRANT and REVOKE, in order to hide certain tuples. The information that will never be seen by a user is the password, user_id, and media_id. These are for the backend users only.

One view that will be needed is the join between User, Preferences, and Newsfeed. This output is important because it ties together a user’s preferences with their sign in and newsfeed information. 

Data: user’s password and ID as well as their preferences and newsfeed information.

Transaction: Verification of user’s password and ID in order to access their preferences and display the correct newsfeed.

Query: for this transaction would be to select the user ID and password to verify they are the correct pair to login with.

Since the view is supposed to be always up-to-date, the preferred way of efficiently implementing a view would be through view materialization. The immediate update strategy, for updating any changes made in the base tables appear in the view, seems to be the best decision for our database. Mainly because we assume that most of the information provided by the user will remain constant with the exception of a few changes to per year. Since the changes are few and will most likely happen around the same time, using the immediate update strategy will be less complex, quick, and relatively easy.

To implement user interaction, a user can:
-search for articles specified by a tag
-delete his/her account
-choose a preferred region
-update account information
-turn on notifications

The database administrators are the only ones who can INSERT, UPDATE, and DELETE contents of the newsfeed relation from the backend.


