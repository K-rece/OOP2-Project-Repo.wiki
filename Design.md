There are 5 main design patterns used throughout this project, which are: 1.) Observer, 2.) Adapter, 3.) Factory, 4.) Strategy and 5.) Template Method. In this section, we will identify where exactly the design patterns are used in the code and the benefits of using these patterns.

1.) Observer

The Observer design pattern consists of 4 classes and an interface. The 5 classes are: TelemetryObserver, TelemetryCollector, EventStore, ActivityMonitor and SessionRecorder. The TelemetryObserver interface is the subscriber/observer, the TelemetryCollector class is the publisher and the EventStore, ActivityMonitor and SessionRecorder classes all implement the TelemetryObserver interface making them concrete subscribers/observers.
<img width="412" height="96" alt="1 1" src="https://github.com/user-attachments/assets/69f5b1b5-d84e-4035-97a4-56cd7a28bdc5" />

Fig. 1.1 – First Observer Code Snippet

This is the subscriber/observer, which contains a single method onEvent(TelemtryEvent event). This method takes a TelemetryEvent parameter which allows the publisher to pass details of an event to subscribers. Consequently, subscribers can utilize event details given and perform various actions on the event in response to notifications from the publisher.
 
<img width="692" height="400" alt="1 2" src="https://github.com/user-attachments/assets/12ae0102-a2c8-4e53-97d6-84568bc8bfdf" />

Fig 1.2 – Second Observer Code Snippet

This is the publisher, which contains a subscription infrastructure that allows subscribers to join the list and also allows current subscribers to unsubscribe from the list as seen in subscribe and unsubscribe methods above. Line 7 - private final List<TelemetryObserver> observers = new CopyOnWriteArrayList<>(); creates the list for storing references to subscriber objects and the publish method on line 17 to line 20 is responsible for broadcasting to all the subscribers in that list.
 
<img width="635" height="457" alt="1 3" src="https://github.com/user-attachments/assets/778b0d1a-00b2-4c3d-8e2a-8ef96b059ec5" />

Fig 1.3 – Third Observer Code Snippet

The actual subscription to the publisher from the concrete classes occurs in the TelemetryExtension class using the underlined code above.

Benefits:

Using the Observer design pattern in this project had many benefits. The main ones are: 1.) It allows loose coupling throughout the system which allows the publisher to broadcast to numerous subscribers without depending on their individual implementations. 2.) It provides clear separation of responsibilities and improves extensibility. This is because new functionality can be added as subscribers, each performing different tasks, without modifying the TelemetryEvent class. 3.) It also provides a central location for distributing telemetry events making event management simpler.

<img width="800" height="648" alt="observerpattern - reduced" src="https://github.com/user-attachments/assets/d3ba1e89-4d25-4aea-8c34-d47888cd22f1" />

Fig. 1.4 – Project’s Observer Design Pattern Class Diagram


2.) Adapter

The Adapter design pattern is utilized in 5 different classes which are ClassAdapter, CompileAdapter, InvocationAdapter, MethodAdapter and PackageAdapter, in order to communicate with BlueJ Extensions API to observe various activities performed by students. This works because the adapter classes mentioned above implement BlueJ’s existing event interfaces (Client Interface). The adapter classes then receive calls from these interfaces and translate these calls into telemetry events that our code can internalize and use.
 
<img width="1303" height="608" alt="2 1" src="https://github.com/user-attachments/assets/49e88339-12a0-458d-8dde-7709df3f7550" />

Fig 2.1 – Adapter Code Snippet

As you can see from the picture above this is a direct application of the Adapter design pattern being used. Firstly, in line 9 the CompileAdapter class implements the BlueJ’s event interface (Client Interface). Then, a TelemetryCollector (Publisher) and a TelemetryEventFactory object are created and stored within the adapter class. These objects are then used to: 1.) Convert a BlueJ event into a telemetry event that our code could understand. This is done by using the compileError method of the TelemetryEventFactory object created, which creates the desired telemetry event for use as shown in line 23 – factory.compileError(…) and 2.) Publish the newly converted telemetry event to subscribers. This is done by using the publish method of the TelemetryCollector object created, as seen in line 23 – collector.publish(…).

Benefits:
The benefits of using the Adapter design pattern are: 1.) It allows compatibility between different interfaces. In this instance, it was used to allow our plugin to communicate with BlueJ’s existing API and 2.) This approach can be reused for different adapters to handle other various types of BlueJ events.

<img width="1300" height="1293" alt="Adapter - reduced" src="https://github.com/user-attachments/assets/cd46e551-3045-43d7-a936-7e25ebf4a2d1" />

Fig. 2.2 – Project’s Adapter Design Pattern Class Diagram


3.)Factory

The Factory design pattern in our project consists of 2 classes which are the TelemetryEventFactory class and the TelemetryEvent class. This allows us to create many different types of telemetry events based on what the student does in BlueJ without having to manually create TelemetryEvent objects throughout the code. Instead, the TelemetryEventFactory class is used as the center for telemetry event creation.

Let’s look at one of the many examples where the Factory design pattern is utilized in the project.
 
<img width="1065" height="522" alt="3 1" src="https://github.com/user-attachments/assets/870d14b3-6b6f-4374-89c3-0243c95c4746" />

Fig. 3.1 – First Factory Code Snippet

For this code snippet, we will only be looking at the first three methods which are compileError, compileSuccess and classCreated. As you can see all TelemetryEvent objects are created only in the TelemetryEventFactory class by using its various methods for different types of telemetry events. Now, other classes can simply declare a TelemetryEventFactory object and call the relevant factory method. Instead of manually creating these objects. This is shown in Fig. 2 in line 23 – factory.compileError(…) and in line 31 – factory.compileSuccess(). It is also shown in Fig. 3.2 below.

<img width="653" height="272" alt="3 2" src="https://github.com/user-attachments/assets/bc45a4a4-d433-4165-ae29-56d27d9366ea" />

Fig. 3.2 – Second Factory Code Snippet

Benefits:

The benefits of using the Factory design pattern are: 1.) It creates a central location for TelementryEvent objects to be created, which prevents duplicated events creation code throughout the project and 2.) It simplifies client code for Adapter classes. The Adapter classes simply just call the factory methods without knowing the internal details of how telemetry events are constructed.


4.) Strategy

The strategy design pattern in this project consists of 3 classes which are: 1.)EventSerilaiser – this is the strategy interface, 2.) JsonEventSerialiser – this is the concrete strategy and 3.)JsonReportExporter – this is the Context. Here is how it works, the JsonReportExporter class maintains a reference to the JsonEventSerialiser class and communicates with this object only through the EventSerialiser (strategy) interface.
 
<img width="551" height="326" alt="4 1" src="https://github.com/user-attachments/assets/e36c4737-bc5b-4e18-98f9-84bd62c59f11" />

Fig. 4.1 – First Strategy Code Snippet

This is shown in Fig. 4.1 above. The JsonReportExporter class then calls the serialise method from the strategy interface each time it needs to run the algorithm without knowing what type of strategy is being used or how the algorithm is executed.

<img width="891" height="100" alt="4 2" src="https://github.com/user-attachments/assets/c00ed6b6-9b36-41c1-8dbc-93671641b507" />
 
Fig. 4.2 – Second Strategy Code Snippet

This is seen in line 31 – serialiser.serialise(…) in Fig. 4.2. Lastly, the TelemetryExtension class creates a JsonEventSerialiser object and passes it to the JsonReportExporter class as shown in Fig 4.3 below. This then allows the TelemetyExtension class to replace the strategy associated with the JsonReportExporter class at runtime.

<img width="557" height="60" alt="4 3" src="https://github.com/user-attachments/assets/7ee8f1b7-c1d9-4030-8eff-045eb72d9641" />

Fig. 4.3 – Third Strategy Code Snippet 

Benefits:

The benefits of using the Strategy design pattern in this project are: 1.) It improves extensibility and flexibility. This is because the use of the strategy design pattern allows for the introduction of new serialization implementations and 2.) It permits loose coupling because the context depends on the strategy interface rather than a specific implementation.

<img width="1620" height="832" alt="strategy" src="https://github.com/user-attachments/assets/03a4e5d0-a9f8-4b1a-9f34-44377371a1f4" />

Fig. 4.4 – Project’s Strategy Design Pattern Class Diagram


5.) Template

The Template Method Pattern consists of 3 classes in the project which are: 1.) ReportExporter abstract class – ReportExporter.export() is the template method, 2.) PdfReportExporter class and 3.) JsonReportExporter class. Here is how these classes work together, the ReportExporter class contains the template method export(…) which essentially defines the steps that every report exporter must adhere to reducing code duplication. As shown in Fig. 5.1 below.
  
<img width="760" height="274" alt="5 1" src="https://github.com/user-attachments/assets/ac4e0ab0-1034-4f55-8292-e9ba2c887da4" />

Fig. 5.1 – First Template Code Snippet 

However, the actually implementation of writing the report differs and is decided by the subclasses of the ReportExporter abstract class. Therefore, both the PdfReportExporter and JsonReportExporter override the inherited write() method and provide their own implementations of the method in their respective classes. As shown in pictures Fig. 5.2 and 5.3 below.

<img width="857" height="419" alt="5 2" src="https://github.com/user-attachments/assets/917a7ec0-623e-4c61-926e-75346b2e5a8d" />

Fig 5.2 – PdfReportExporter class implementation of the write(…) method

 
<img width="865" height="445" alt="5 3" src="https://github.com/user-attachments/assets/84fccaa0-e87b-4c98-aab6-3591844d62e4" />

Fig 5.3 – JsonReportExporter class implementation of the write(…) method

Benefits:

The benefits of utilizing the Template method design pattern in this project are: 1.) It reduces duplicated code throughout the project. This is because common export operations are implemented once in the ReportExporter class so the other subclasses don’t have to and 2.) It improves extensibility because we can use the same approach to introduce different types of report exporters.
 
<img width="1712" height="940" alt="template" src="https://github.com/user-attachments/assets/4ccc3dae-159b-4f55-8a4a-1ef24624fc72" />

Fig 5.4 – Project’s Template Method Design Pattern Class Diagram


Fig. 6 – Complete Project’s Class Diagram
(For the full image please navigate to the diagrams folder)

<img width="1176" height="541" alt="Complete Class Diagram - reduced" src="https://github.com/user-attachments/assets/1a6caf64-e062-4129-a59a-dec174b89442" />




 




