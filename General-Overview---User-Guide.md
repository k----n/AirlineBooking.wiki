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
It is possible to login with this new user now.  

## Logging In

1. Type '0' into terminal and press enter  
2. Follow prompts to login, re-attempt if error occurs or enter '1' to create a new account  

## Search/Booking a Flight

After successfully logging in:  
1. Type '0' into the terminal and press enter  
2. Enter a source as an airport code, or city name or airport name; the closest matching results will be returned  
3. Enter a destination as an airport code, or city name, or airport name; the closest matching results will be returned  
4. Enter a date in the format 'DD-MON-YYYY'   
All results that match or partially match the entered criteria is returned.  

## List Existing Booking(s) and View Detailed Information

1. Type '1' into terminal and press enter  
2. Enter row number to view detailed information about booking; if no flights exist press enter to go back to the main menu  

## Cancel Existing Booking(s)

1. Once detailed information is being viewed  
2. Type 'cancel' and press enter to cancel booking; you will return to the List Existing Booking(s) screen  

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

## Searching and booking a round trip  
1. Type
2. Enter a return date in the format 'DD-MON-YYYY' 
If there are any valid trips they are displayed
3. Choose a trip by entering a number corresponding to the trip and press enter
