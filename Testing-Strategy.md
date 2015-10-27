**User Testing**  *A user 'script' to test possible situations a user nay experience starting from opening the program to logging out*   
1. An initial set of test data was added to the Oracle database.   
2. Log into an existing user: "steven@email.com", "pass"  
3. Logout, go to create a new user  
4. Enter the new user menu, type invalid strings that break the constraints: "thisemailismorethan20characerslong@email.com", "longpassword"  
5. Enter valid strings and create a new user and log into that user: "kalvin@email.com", "pass"  
6. Enter the search for flights and book menu   
7. Search for flights:  "YEG", "yul", "22-sep-2015"  
8. Select the option to sort by connections: "1"  
9. Select the flight "6" to book  
10. Enter "Kalvin" as a name, and then "Canada" for the country field
11. Search for a different flight, this time sorting by price: "0"  
12. Enter "Kalvin" and "Canada" again  
13. Book flight 4  
14. Go back to main menu and enter the "View Detailed Information about Bookings" menu  
15. View details on the flight that was selected earlier: "1"  
16. Cancel flight 1 by inputting "cancel"  
17. Book a round trip  
18. See details  
19. Return to the main menu and logout  

