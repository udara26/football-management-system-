# football-management-system-
Project Description

This project is a Football Management System developed using Java and Object-Oriented Programming (OOP) principles. The system simulates the management of football clubs in a premier league, allowing users to manage teams, matches, and league statistics through both a console-based interface and a graphical user interface (GUI).

 Key Features
Create, delete, and manage football clubs in the league
Maintain detailed club statistics such as wins, draws, losses, goals scored, and points
Display the Premier League table sorted by points and goal difference
Add and manage match results with automatic updates to team statistics
Generate random matches with dynamic scores
Search and display matches based on specific dates
Sort teams based on goals scored and number of wins
Save and load system data using file handling (no database used)
 System Design
Implemented a base class SportsClub with common attributes
Extended using subclasses:
FootballClub
UniversityFootballClub (U23)
SchoolFootballClub (U18)
Developed a PremierLeagueManager class implementing league operations
Used an interface LeagueManager to define system functionalities
Technologies Used
Java
Object-Oriented Programming (OOP)
Java Collections Framework
File Handling (Data Persistence)
Java Swing (GUI)
 Functional Modules
 Console Application
Menu-driven system for:
Adding/removing clubs
Viewing statistics
Managing matches
Saving and loading data
 Graphical User Interface (GUI)
Display league standings in table format
Sort data dynamically
Generate random matches
Search matches by date
View match history
 Data Management
All data is stored using file handling
System supports data persistence between runs
No database is used as per requirements

* Code Quality
Well-structured and modular design
Clear naming conventions
Proper use of OOP principles
Maintainable and readable code
* Future Improvements
Web-based interface
Advanced analytics and reporting
Integration with databases
Real-time match simulation

This project demonstrates strong understanding of:

Java programming
OOP concepts
Data structures
File handling
GUI development
