## bookings
* make(user, row, connection): function to create a booking based off the user's input of name and country  
* genTicket(cursor): function to generate a ticket  
* list(connection, user): function to display the results in the terminal in a easy to read table  
* round_trip(user, row, return_date, connection): create a round trip based off the entered date      

## database
* connect(connection_url): function to connect to oracle database
* process(option, connection, current_user): function to process user chosen selection
* cursor(connection): create cursor for connection
* close(connection, cursor): close connection and/or cursor
* read(query = None, cursor = None): read data from a printer and print what was read  

## login
* login(connection): login screen to login and signup to manage airline flights.
* logout(connection, user): logout user and record current time as last_login
* createUser(email, password, cursInsert): create user  

## main
* main(): establishes a connection to Oracle database based off the user's login and then takes the user to the login menu  

## menu
* clearScreen(): Clears the screen for menus.
* main(user): Displays the login menu and all the possible options for the user to choose from. Handles the interaction from the user after they have entered a choice      

## search  
* create_views(cursor): function that creates all the views in SQL that contains all the relevant information of available flights and good connections
* search_flights(connection, user): prompts the user for a source, destination and date. Then returns the results after searching from the created views  

## setup - only used if a new data set must be setup  
* execSQL(sqlFile, cursor): execute a SQL file  
* checkTable(dropTablesfile, cursor): drops existing tables to avoid conflicting when creating and entering new data  
* createTable(mode = 0, connection = None, database_spec = None, drop_tables = None): Uses previous functions to setup tables after connecting to the database  

## user
* User class: indicates whether user is an airline agent or not
* record_dep(connection): Allows airline agent to record departure time from list of scheduled flights.
* record_arr(connection): Allows airline agent to record arrival time from list of scheduled flights.  

## bookings
* list(connection, user): Lists the bookings of the user with options to get more info cancel booking.  

## verify
* char10(input): Verifies that input is char(10).
* char20(input): Verifies that input is char(20).  
* char4(input): Verifies that input is char(4).  
* char30(input): Verifies that input is char(30).
* rowSelection(entry, max): Verifies that entry is within row selection range.  
* isTimeFormat(input): Verifies that input is in 'HH:MM'.  
* isDateFormat(input): Verifies that input is in 'DD-MM-YYYY'.  