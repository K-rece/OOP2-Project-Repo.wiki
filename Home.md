Welcome to the OOP2-Project-Repo wiki!


Introduction

Group 16: Ubayd Razack-816047753, Krece Hayes-816042414 and Justin Craigwell-816044627

Project Purpose

The purpose of this project is to design and develop a data analytics BlueJ plugin which collects, formats and analyzes user telemetry data. Also, the plugin allows users to produce a PDF report and a JSON file with their collected telemetry data.

Project Roles

Krece Hayes – Telemetry Data Collection 
Ubayd Razack – Data Formatting, Export and Reporting
Justin Craigwell – Unit Testing and Quality Assurance

Project Scope

Our BlueJ plugin will focus on capturing the behaviour and habits of students while they work. Firstly, the plugin will track the opening and closing of projects, along with the creation and removal of classes. The main purpose of this data will be to show how students structure and organize their work. GUI activities such as idle time, tools used and typing activity will also be tracked in order to observe where students get stuck and what methods they use as solutions. Finally, our plugin will also log compile time, success/failure and error messages and types, which will allow for the teaching material to be revised to focus more on weaker topics.

The final JSON report will hold an event log and summary. It will include session metadata such as session id, session time, total compilations, successful and failed compilations and time between compiles. These give an overview of the effort required, pacing and difficulty of assignments. In addition, the PDF report will include a thorough summary of data displayed in various charts and tables. This data will be comprised of the time spent coding vs time spent idling, error messages and types, which topics caused the most problems, and a timeline of class creations and method definitions.

Our plugin will be built into the BlueJ environment using BlueJ’s extension API. This ensures that students’ coding experience will not be hindered in any way and also validates the integrity of the data that will be collected. The plugin will utilize a temporary storage system to store latest telemetry events during the session which will be aided by a basic multi-threading system to ensure that the plugin does not freeze the BlueJ GUI. Upon closure of BlueJ our plugin will save the relevant telemetry data and session metadata before clearing its temporary storage.


Scope Objectives

For the Telemetry Data Collection section done by Krece Hayes, the scope objectives were: 
๏ Project and Class Lifecycle: Creation, modification, and deletion of Java projects and classes.
๏ Editor Interactions: Typing cadence, idle time, and frequency of edits.
๏ Compilation Events: Successful compilations vs. compilation errors (including error codes, messages, and affected line numbers).
๏ Execution Events: Program runs, runtime exceptions, and console output summaries.

For the Data Formatting, Export and Reporting section done by Ubayd Razack, the scope objectives were:
๏ Serialise all collected telemetry events into a well-structured, time-stamped JSON schema.
๏ Ensure the JSON output is clean, easily parseable, and includes session metadata (e.g., student ID 
placeholder, total session duration, total compilation attempts).
๏ Process the collected telemetry to generate a professional PDF report at the end of a session or on manual export.
๏ The report should include visual or tabular summaries, such as:
‣ Total active coding time vs. idle time.
‣ Frequency breakdown of compilation errors encountered.
‣ Progression timeline of class creations and method definitions.

For the Unit Testing and Quality Assurance section done by Justin Craigwell, the scope objectives were:
๏ To write comprehensive JUnit 5 test suites to validate internal components independently of the BlueJ GUI interface.
๏ Test suites must achieve a minimum code coverage target (e.g., 75%+) and cover:
‣ Telemetry Parser & Event Listeners: Verifying that editor actions correctly trigger and map to internal data models.
‣ JSON Serialiser: Validating that data objects correctly translate into valid JSON text structures.
‣ Report Data Aggregators: Testing mathematical calculations (e.g., active time sums, error ratios, compile success rates) consumed by the PDF generator
