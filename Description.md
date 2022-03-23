```diff
+State of System:
```
All features of the program (adding to and removing from database and local memory, find, listing upon opening the program, and editing existing entries) are working as intended.

```diff
+List of Classes:
```
_**Address:**_ This class creates an address. It gets the street, city, state and zip code to create an address.

_**AddressBook:**_ This class creates an address book of address entries. It uses a tree map to add, remove and find entries in local memory with an efficiency of O(log(n)).

_**AddressEntry:**_ This class creates an address entry. It has the variables: name, address, phone, email, and id to create an AddressEntry.

_**Name:**_ This class creates a Name. It has the variables: firstName and LastName to create a full name.

_**activePanel:**_ This class creates the panel for our GUI

_**AddressBookApplication:**_ This class is the GUI for the address book application. It provides the user a GUI that displays all the current entries in the ADDRESSENTRYTABLE and lets the user to search, add, edit and remove entries. All the entries that are added are added to the database and into the tree map. It also updates both the database and tree map when an entry is deleted or edited. When searching for an entry, it is only searching in local memory. 

```diff
+Scrum Board
![scrumboardjpg](https://user-images.githubusercontent.com/70995300/159632707-2cc3d8cb-1087-4579-a7f5-8605d78a4de6.jpg)
```

