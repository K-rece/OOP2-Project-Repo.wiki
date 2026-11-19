## Overview 

The plugin is tested with JUnit test classes. The tests check the plugin's own logic such as creating and recording events, tracking methods and idle time, calculating statistics, and writing the JSON and PDF files, without opening BlueJ. The classes that only connect to BlueJ's API were tested by hand inside BlueJ instead. In total, there are 70 tests in 13 classes and they all pass.


## Test Summary 

### Telemetry collection
 
| Test class | Tests | What it tests|
|---|---|---|
| `TelemetryEventTest` | 3 | An event stores its type, timestamp and data; its data can't be changed afterwards |
| `TelemetryEventFactoryTest` | 8 | Every factory method builds an event with the right type and data, and if timestamps are set correctly |
| `TelemetryCollectorTest` | 3 | Every subscribed observer receives a published event, an unsubscribed observer stops receiving them, and if publishing with no subscribers does nothing |
| `MethodTrackerTest` | 6 | The first compile reports every method; later compiles report only new ones; classes are tracked separately; overloaded methods count as different methods; a removed method counts as new if it comes back |
| `ActivityMonitorTest` | 8 | Typing produces edit events with the number of characters changed; the student goes idle after 60 seconds, backdated to their last activity; an edit, a compile or any other event ends idle time |
 
### Data Formatting and Exporting
 
| Test class | Tests | What it checks |
|---|---|---|
| `SessionRecorderTest` | 10 | Opening a project starts a session, events before a session are ignored, each session gets a new ID, the student ID is used when set and the placeholder is used when it's missing or blank |
| `SessionInfoTest` | 3 | Session duration is end time minus start time, if a zero-length session is allowed, an end time before the start time is rejected |
| `SessionStatisticsTest` | 5 | Successful and failed compiles are counted, the average gap between compiles is calculated correctly, whatever order the events arrive in, and if non-compile events are ignored |
| `ReportDataTest` | 9 | Active and idle time add up correctly, including unfinished idle periods; compile errors are counted most frequent first, the compile success rate is correct, the timeline holds only class creations, deletions and new methods|
| `JsonEventSerialiserTest` | 5 | Each event's type, timestamp and data are written to JSON, session metadata and the compile summary are included, and events are in time order; an empty session gives zero counts |
| `PdfReportMakerTest` | 5 | The PDF contains every section, an empty session shows placeholder text, a long timeline continues onto extra pages, unsupported characters don't crash it, and durations are formatted correctly |
| `ReportExporterTest` | 3 | File names contain the project name and session start time, unsafe or empty project names are cleaned and valid JSON and PDF files are written to the project folder |
| `ExportServiceTest` | 2 | One file is written per exporter and if one format fails, the others are still written |

## Manual Testing

The plugin was installed in BlueJ and these were manually checked:
 
- **Correct Compile counts:** compiling twice successfully and once with an error gives 2 successful and 1 failed compile in the report. An earlier version also counted BlueJ's own background compiles, which was fixed by counting only compiles the user starts
- **Errors:** compile errors appear in the JSON with the file, line number and message, and in the PDF's error table
- **Methods and classes:** new classes and methods appear in the PDF's timeline
- **Idle time:** leaving BlueJ untouched for over 60 seconds starts the recording of an idle period
- **Export:** JSON and PDF files are saved in the project folder when the project closes, and from **Tools → Export Telemetry Report**.
- **Student ID:** the ID entered in **Tools → Preferences → Extensions** appears in both reports.

## How to run tests

```
mvn test
```

## Demo Video

[Demo Video Youtube Link](https://youtu.be/72RlhmbK3Zo)

