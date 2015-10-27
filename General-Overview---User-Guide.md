## General Usage Flowchart
![](http://i.imgur.com/xNtnolK.jpg?1)

## Running System

1. cd to directory of main.py
2. type 'python3 main.py' and press enter

## Connecting to Oracle Database

1. Enter Oracle username and password as prompted

## Creating An Account within the system  

This step may be skipped if you already have an account. Proceed to "Logging In"  

1. Type '1' into terminal and press enter  
2. Enter an e-email that is up to 20 characters and press enter  
3. Enter a password that is up to 4 characters and press enter   

A new user account is created in the database based off what was entered in the previous two prompts.  
It is now possible to login with this new user.  

## Logging In

1. Type '0' into terminal and press enter  
2. Follow prompts to login, re-attempt if error occurs or enter '1' to create a new account  

## Search/Booking a Flight

After successfully logging in:  

1. Type '0' into the terminal and press enter  
2. Enter a source as an airport code, or something similar to a city name or airport name; the closest matching results will be returned  
3. Enter a destination as an airport code, or something similar to a city name airport name; the closest matching results will be returned  
4. Enter a date in the format 'DD-MON-YYYY'           

5.1. Enter 0 and hit enter to sort by prices by lowest to highest   
5.2. Enter 1 and hit enter to sort by number of connections where direct flights are listed first   

All results that match or partially match the entered criteria with the chosen search option is returned. If no flights exist, there will be a message saying No flights are found and pressing enter will return to the main menu   

6.1. To search for round-trips: enter "yes" and enter the a return date in the format 'DD-MON-YYYY'  
6.2. To book a flight: enter "no when asked about round trips. Now choose a row number corresponding to the flight    
7. Enter a name to be connected to the booking  
8. Enter a country (up to 10 characters is accepted) to be connected to the booking  
9. After seeing a confirmation message that the booking has been created successfully, press enter to return to the main menu  


## List Existing Booking(s) and View Detailed Information

1. Type '1' into terminal and press enter  
2. Enter a row number to view detailed information about a existing booking; if no flights exist press enter to go back to the main menu
3. To cancel a booking please look under the "Cancel Existing Booking(s) section   
4. After viewing an existing booking pressing enter will return to the "existing bookings" menu allowing another booking to be viewed  
5. Pressing enter will return to the main menu  

## Cancel Existing Booking(s)

1. Choose a existing booking     
2. Type 'cancel' and press enter to cancel booking; the program will return to the List Existing Booking(s) screen where another booking can be selected  
3. Pressing enter will return to the main menu

## Logout or Exit

If logged in:  

1. Type '2' into terminal and press enter to logout  

Afterwards, or if already in the login menu:  

2. Type '2' into terminal again and press enter to exit the program 

## Record Flight Departure

This feature is only available for airline agents. If the 3 option appears in your menu, you are an airline agent.  

1. Type '3' into terminal and press enter  
2. Type in row number of flight you would like to modify  
3. Enter new time in 'HH:MM' format, you will be returned to the list of flights. You can select more flights to modify or press enter to exit.  

## Record Flight Arrival

This feature is only available for airline agents. If the 4 option appears in your menu, you are an airline agent.  

1. Type '4' into terminal and press enter  
2. Type in row number of flight you would like to modify  
3. Enter new time in 'HH:MM' format, you will be returned to the list of flights. You can select more flights to modify or press enter to exit.  

## Data flow diagram
![](http://i.imgur.com/jAElQaU.jpg)