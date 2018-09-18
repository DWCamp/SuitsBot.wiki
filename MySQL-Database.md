# MySQL Database Documentation
This document provides the blueprint for the database which supplies SuitsBot. Each section describes a different table and the parts of the bot which require it.

***

## Cache
### Description
A general catch-all table for storing local variables so that they survive reboots. Data is stored in a key-value pair

### Fields
* ID | varchar(20) | Null(NO)
* Value | blob | Null(YES)

### Required by
* `!colton`
* `!dev playing`
* `!meow`
* `!yiff`

***

## ListDetails
### Description
This table holds the details for each user list. The existence of an entry in this list is what lets the bot know that the list exists, even if there are no elements within the list. Contains the title and thumbnail for each list

### Fields
* User | char(18) | Null(NO)
* ID | blob | Null(NO)
* Title | blob | Null(YES)
* ThumbnailURL | blob | Null(YES)

### Required by
* `!bestGirl`
* `!list`

***

## Lists
### Description
Contains the elements of each users's lists. Every list from every user is stored in the table with the user's and table's ID for reference. The ListIndex is stored as a value as well since the table is unordered

### Fields
* User | char(18) | Null(NO)
* ID | blob | Null(NO)
* ListIndex | int(11) | Null(NO)
* Element | blob| Null(YES)

### Required by
* `!bestGirl`
* `!list`

***

## Swears
### Description
A user table which stores the number of swears and 

### Fields
* ID | char(18) | Null(NO)
* Words | int(11) | Null(NO)
* Swears | int(11) | Null(NO)

### Required by
* `!dev swears`

***

## Synonyms
### Description
The list of synonyms that the bot uses to convert one search to another in the `!anime` command. Each synonym has a type associated with it, so specify whether its a synonym for a show or a character, represented as the strings `ANIME` and `CHARACTER`

### Fields
* Type | varchar(20) | Null(NO)
* ChangeTo | blob | Null(NO)
* ChangeFrom | blob | Null(NO)

### Required by
* `!anime`

***

## Tags
### Description
The table which contains the tags for the `!tag` command. Each tag has an owner, which is either a server, a user, or `null` depending on which domain the tag belongs to. The domain is specified with the strings `global`, `server`, and `user`

### Fields
* Owner | char(18) | Null(YES)
* KeyString | int(11) | Null(NO)
* ValueString | int(11) | Null(NO)
* Domain | varchar(10) | Null(NO)

### Required by
* `!tag`

***

## Users
### Description
A table which stores the name and ID for every user it encounters

### Fields
* ID | char(18) | Null(NO)
* Name | varchar(32) | Null(NO)

### Required by
* Not required, but helpful for reference during debugging