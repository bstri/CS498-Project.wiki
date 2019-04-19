## File Structure
* **MonthlyView.cs** Form: Main form class, responsible for displaying all the days in a month and the events on those days
* **AddEventForm.cs**: Dialog that allows the user to add an event to the calendar; interfaces with DbManager.
* **AddProjectForm.cs**: Dialog that allows the user to add a project to the calendar; interfaces with DbManager.
* **Event.cs**: Simply the Event class which we use to store appointments from the database for the calendar to use.
* **Project.cs**: Same idea as above: a class we use to store Projects from the database for the calendar to use.
* **DbManager.cs**: Interface with the database responsible for storing the calendar events
* **DayFrame.cs**: Class inheriting from Panel that MonthlyView controls and inserts into each grid cell, responsible for displaying day of month number and a summary of the day's events
* **Program.cs**: Main program, controls the flow of the application
* **DayFrameTest.cs**: Contains the tests for the main part of the calendar.
* **DbManagerTest.cs**: Contains the tests for the database.

## Tasks Completed
* Monthly view calendar design
  * Grid of days, dynamically numbered based on month and year
  * Ability to switch months
  * Labels for days of the week
  * Add event button
  * Add project button

* Add Event form designed

* Add Project form designed

* Delete Event option added

* Edit Event option added

* Verbose day view added

* Interaction between calendar and database
 * Can now go between Event and sqlRow
 * Can display appointments in the appropriate day space
 * Can now go between Project and projectRow
 * Can display projects in the appropriate day space

* Current day highlighting
* Project cascade/coloring

