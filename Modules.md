## database
## login
## menu
## search
## user
* User class: indicates whether user is an airline agent or not
* record_dep(connection): Allows airline agent to record departure time from list of scheduled flights.
* record_arr(connection): Allows airline agent to record arrival time from list of scheduled flights.
## bookings
* list(connection, user): Lists the bookings of the user with options to get more info cancel booking.  

## verify
* char20(input): Verifies that input is char(20).  
* char4(input): Verifies that input is char(4).  
* rowSelection(entry, max): Verifies that entry is within row selection range.  
* isTimeFormat(input): Verifies that input is in 'HH:MM'.  
* isDateFormat(input): Verifies that input is in 'DD-MM-YYYY'.  
