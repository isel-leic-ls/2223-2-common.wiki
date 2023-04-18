# Demonstration Guide #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration. Within this time frame,one or more selected students 
must complete the following steps: 

1. Clone the group repo to a new folder.
2. Checkout the phase 2 tag (`0.2.*` tag).
3. Use gradle at command line, to clean and build the project.
4. Use gradle at command line, to clean and build the project again.
5. At command line, launch HTTP Server with Postgres implementation 
6. With Postman, do the following actions through the API:
   1. Create two users
   2. List the boards of the first user   
   3. Try to create another user with the same email of the first 
   4. Create two boards with the previous users, each board has the two users
   5. List the boards of the first user   
   6. Create two lists in the first board
   7. Add three cards to the first list and two to the second
   8. Show the details of the first list
   9. Try to get the list details for a non-existing list (e.g. /boards/1/lists/10000)
   10. List all cards in the first list using a page of length 2, going through all the pages.
   11. Show the details of one card 
   12. Delete one card
   13. Try to show the details of the deleted card
7. Launch the browser
8. Go to the application root and follow all edges of the navigation graph