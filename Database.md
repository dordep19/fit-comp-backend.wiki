# Fitness Competitions Database

The fitness competitions relational database schema is used to keep track of user profile/health data and competition group data. Four tables are included in this database:

## users

This table stores user profile data and contains the following fields:
* id - int - Unique user ID
* first_name - varchar(255) - User's first name
* last_name - varchar(255) - User's last name

Primary key: id

## data

This time series table stores user health data and contains the following fields:
* user_id - int - ID of user
* date - date - Date of data entry
* steps - int - Steps walked by user on this day
* calories - int - Calories burned by user on this day
* distance - int - Distance covered by user on this day
* weight - int - Weight of user on this day

Primary key: user_id, date

Foreign keys: user_id (users.id)

## competitions

This table stores fixed domain metadata and contains the following fields:
* id - int - Unique competition ID
* type - varchar(255) - Type of competition (Steps, Distance, Calories Burned, Weight Loss)
* start_date - date - Start date of competition
* end_date - date - End date of competition

Primary key: id

## assignments

This junction table tracks which user is enrolled in which competition and contains the following fields:
* id - int - Unique assignment ID
* user_id - int - ID of user enrolled in the competition
* comp_id - int - ID of competition that user is enrolled in
* admin - boolean - Admin status of user in competition

Primary key: id

Foreign keys: user_id (users.id), comp_id (competitions.id)