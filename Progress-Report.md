## File Structure
* **MonthlyView** Form: Main form class, responsible for displaying all the days in a month and the events on those days
* **AddEventForm**: Dialog that allows the user to add an event to the calendar; interfaces with DBManager
* **DBManager**: Interface with the database responsible for storing the calendar events
* **DayFrame**: Class inheriting from Panel that MonthlyView controls and inserts into each grid cell, responsible for displaying day of month number and a summary of the day's events
* **Program**.cs: Main program, controls the flow of the application

## Tasks Completed
* Monthly view calendar design
  * Grid of days, dynamically numbered based on month and year
  * Ability to switch months
  * Labels for days of the week
  * Add event button

* Add Event form designed

* Interaction between calendar and database
 * Can no go between Event and sql_row
 * Can display appointments in the appropriate day space

* Current day highlighting

