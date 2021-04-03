Welcome to the Timebank wiki!


IMPLEMENTATION OF TIME BANKING USING ANDROID STUDIO

Project submitted in partial fulfillment of the degree

BACHELOR OF TECHNOLOGY

IN

COMPUTER SCIENCE AND ENGINEERING

Submitted by
Ajay Venkatesh Gunturu (O162026)
Neela Prasad Hasavathu (O161991)
Puroshotham Naidu
Sravani
Sruthi





Dept. of Computer Science and Engineering

APIIIT ONGOLE
Kadapa - 516329
April 2021



			
		R	RAJIV GANDHI UNIVERSITY OF 					KNOWLEDGE AND TECHNOLOGIES
			DEPARTMENT OF
			COMPUTER SCIENCE ENGINEERING

				CERTIFICATE
This is certify that the project report entitled “Implementation of Time Banking using Android Studio” submitted by G. Ajay Venkatesh (ID.no: O162026), H. Neela Prasad (ID.no: O161991), S. Sravani  (ID.no: O161526), M Purushotham Naidu (ID.no: O161340), T. Sruthi (ID.no: O162072) to the Department of Computer Science and Engineering, Rajiv Gandhi University of Knowledge Technologies, RKValley, Kadapa, during the academic year 2020-2021 is a partial fulfillment for the award of Under graduate degree of Bachelor of Technology in Computer Science and Engineering, is a bonafide record carried out by him under my supervision. The project has fulfilled all the requirements as per as regulations of this institute and in my opinion reached the standard for submission.


Lecturer
MR. M. KRISHNA
ASSISTANT PROFESSOR
DEPT OF CSE
IIIT ONGOLE.


ACKNOWLEDGEMENTS

I am highly indebted to Mr.M.Krishna sir for their guidance and constant supervision as well as for providing necessary information regarding the project and also for their kind co-operation, encouragementand their support in completing the project.
	I would like to express my special gratitude and thanks to branch coordinator  Mr.Ananth Rao sir for giving me such attention and time. I have taken efforts in this project. However, it could not have been possible without the kind support and help of many individuals and RGUKT. We would like to extend my sincere thanks to all of them.
	I have taken efforts in this project. However, it could not have been possible without the kind support and help of many individuals and RGUKT.We would like to extend my sincere thanks to all of them.
	My thanks and appreciation also go to my colleague in developing the project and people who have willingly helped me out with their abilities.

ABSTRACT

Time Banking is a system that lets people to invest their free time in others’ work and re-collect it when they need it. It lets people use time, instead of money, to pay for goods and services. People simply trade an hour of their time for an hour of someone elses’. It doesn’t matter whether that time is spent on highly skilled work, like plumbing, or a simple job like doing laundry; if you give an hour, you get an hour.

	This project tries to implement the concept of time banking in colleges using web-based technologies. We aim to build a community in which people value social ties and relationships. The time bank model was built on a few core values, Value Everyone,  Reciprocity, work has value beyond monetary terms, Social Networks, and Respect for Others.


KEYWORDS:  time bank
FEATURES
•	Login and Registration for users
•	Posting a task
•	Displaying all uncompleted tasks to all users
•	Request to do a task
•	Updating the profile of user
•	Connecting to Firebase database and retrieving the information from it


CONTENTS

CERTIFICATE					…………………………
ACKNOWLEDGEMENTS2			…………………………
ABSTRACT3					…………………………
CONTENTS4					…………………………
1. INTRODUCTION				…………………………
	1.1 What is Time Banking		…………………………
	1.2 Five Core Values of Time Banking	…………………………
2. SYSTEM ANALYSIS				…………………………
	2.1 Project aims and objectives		…………………………
	2.2 Existing approach			…………………………
	2.3 Proposed approach			…………………………
	2.4 Scope of investigation		…………………………
3. REQUIREMENT SPECIFICATION	…………………………
	3.1 Functional Requirements		…………………………
	3.2 Software Requirements		…………………………
	3.3 Hardware Requirements		…………………………
4. SYSTEM DESIGN				…………………………
	4.1 System architecture			…………………………
		4.1.1 Hardware Architecture	…………………………
		4.1.2 Software Architecture	…………………………
	4.2 Database Design			…………………………
	4.3 System Diagrams			…………………………
5. SOFTWARE ENVIRONMENT		…………………………
	5.1 Android					…………………………
		5.1.1 What is android		…………………………
5.1.2 Features of android				…………………………
		5.1.3 Android Architecture		…………………
		5.1.4 Core concepts of Android Studio	…………………
	5.2 Firebase						…………………
		5.2.1 Firebase Introduction		…………………
		5.2.2 Features of Firebase		…………………
6. SYSTEM IMPLEMENTATION			…………………
	6.1 Source Code					…………………
7. SYSTEM TESTING					…………………
8. SAMPLE SCREENSHOTS				…………………
9.CONCLUSION						…………………
10. REFERENCES					…………………

1. INTRODUCTION

1.1 WHAT IS TIME BANKING
	Time banking is a kind of money. Give one hour of service to another, and receive one time credit. For one person to earn a time credit, however, someone else has to agree to give it. Time banking happens when a network or circle of members have agreed that they will give and receive credits for services that other members provide. Those networks are called “time banks.” That’s almost it.
	To be successful, time banks need leadership – or perhaps the better word is “governance.” They need agreements around what’s OK and what’s not OK in relation to earning and spending. To guide those, one additional and most important aspect of time banking is the core values.
1.2 THE FIVE CORE VALUES OF TIME BANKING
	Edgar Cahn is the founder of modern time banking. He noticed that successful time banks almost always work with some specific core values in place. In his book No More Throw-Away People, he listed four values. Later, he added a fifth. These have come to be widely shared as the five core values of time banking – and most time banks strive to follow them. They are a strong starting point for successful time banking.
Asset : Every one of us has something of value to share with someone else.



Redefining Work: There are some forms of work that money will not easily pay for, like building strong families, revitalizing neighbourhoods, making democracy work, advancing social justice. Time credits were designed to reward, recognize and honor that work.

Reciprocity: Helping that works as a two-way street empowers everyone involved – the receiver as well as the giver. The question: “How can I help you?” needs to change so we ask: “Will you help someone too?”. Paying it forward ensures that, together, we help each other build the world we all will live in.

Social Networks: Helping each other, we reweave communities of support, strength & trust. Community is built by sinking roots, building trust, creating networks. By using time banking, we can strengthen and support these activities.

Respect: Respect underlies freedom of speech, freedom of religion, and everything we value. Respect supplies the heart and soul of democracy. We strive to respect where people are in the moment, not where we hope they will be at some future point.

2.SYSTEM ANALYSIS

	Analysis is the detailed study of the various operations performed by a system and their relationships within and outside of the system. A key question is: “What must be done to solve the problem?” One aspect of analysis is defining the boundaries of the system and determining whether or not candidate systems should consider other related systems. During analysis data are collected on the available files decision points and problems handled by the present system.

2.1 PROJECT AIMS AND OBJECTIVES
						
	The objective of our project is to implement the concept of time banking in colleges using web-based technologies. We aim to build a community in which people value social ties and relationships.

2.2 EXISTING APPROACHES

	The time bank model was built on a four-pillared philosophy, coining the theory of co-production: every person is an asset, work has value beyond monetary terms, reciprocity is beneficial, and social networks build community (Cahn, 2004). Because of this, the alternative currency has been associated with strengthening local networks of mutual support through an egalitarian system of reciprocity (Seyfang, 2004). Programs have been primarily implemented on a small-scale throughout the United States and Europe, and are typically housed within larger organizations, such as hospitals, universities, and eco-villages (Cahn, 2004).
	In action, time bank members earn credit for volunteering their time helping someone, and are then able to spend that credit on other services offered within the network


2.3 PROPOSED APPROACH

	The proposed approach aims to implement time banking in colleges using new technologies. We mainly focus on creating a good environment for students in colleges. We focus on reciprocity and social networks of the core values of Time banking.

2.4 SCOPE OF INVESTIGATION

	We will be implementing time banking in colleges. Time banking is a concept that can be implemented in various communities like our own neighbourhood or a school etc. Since we are implementing time banking in colleges, the functionalities of this project is limited. This project can be implemented on larger scale communities like a small village or fairly big neighbourhood.
3. REQUIREMENT ANALYSIS

	Requirement Analysis, also known as Requirement Engineering, is the process of defining user expectations for a new software being built or modified. It is sometimes referred to loosely by names such as requirements gathering or requirements capturing. Requirements analysis encompasses those tasks that go into determining the needs or conditions to meet for a new or altered product or project, taking account of the possibly conflicting requirements of the various stakeholders, analyzing, documenting, validating and managing software or system requirements.

3.1 REQUIREMENT SPECIFICATION

3.1.1 Functional Requirements

•	Registering new users
•	Logging in users
•	User must be able to post a task
•	Displaying available tasks to be performed
•	User must be able to select a task to do
•	Notify about who selected the task
•	Updating the profile of the user
•	Showing the top 5 users

3.1.2 Software Requirements

	To develop the application the following are the software requirements

•	Operating System: Windows 7 or updated versions
•	Language: Android SDK Java
•	Database: Firebase (No SQL database)
•	Tools: Android Studio IDE, Firebase, Adobe XD
•	 Technologies used: Java, JSON, XML

	For running the application, the following are the software requirements

•	Operating System: Android 5.0 or higher (API level 21)
•	Network: Wi-Fi, Internet or Cellular Networks

3.1.3 Hardware Requirements

	To develop the application the following are the hardware requirements

•	Processor: intel i5 9th gen or higher or equivalent processors
•	RAM: minimum 3GB, 8GB recommended(+1GB for android emulator)
•	Space on hard disk: 2GB of available disk space minimum, 4GB recommended(500MB for IDE plus 1.5GB for Android SDK and emulator system image)
•	1280 x 800 minimum screen resolution

	For running the application the following are the hardware requirements

•	Device: Android 5.0 or higher
•	Minimum space to execute: 500MB


4. SYSTEM DESIGN

	Systems design is the process of defining the architecture, product design, modules, interfaces, and data for a system to satisfy specified requirements. Systems design could be seen as the application of systems theory to product development. There is some overlap with the disciplines of systems analysis, systems architecture and systems engineering.

4.1 SYSTEM ARCHITECTURE

	A system architecture is the conceptual model that defines the structure, behavior, and more views of a system. An architecture description is a formal description and representation of a system, organized in a way that supports reasoning about the structures and behaviors of the system.

4.1.1 Hardware Architecture

	Hardware architecture refers to the identification of a system's physical components and their interrelationships.

	The hardware components used by the application are provided by the mobile. The application uses hardware components that are already organized by the android os. It connects to the internet by using mobile data or wi-fi or any other means which we use to communicate with the database.

4.1.2 Software Architecture

	Software architecture refers to the fundamental structures of a software system and the discipline of creating such structures and systems. Each structure comprises software elements, relations among them, and properties of both elements and relations.
	The application contains the following modules:

Home Activity:

	This module contains a bottom navigation view which can be used to navigate through various activities and fragments of the app. Each tab  has different functionality. There will be four tabs and a floating action button. First tab will be for showing the tasks available for users to do.
Second tab will be for showing the notifications about a task which the user posted. Third tab will be for showing the leader board and finally the fourth tab is to update the profile of the user.The floating action button is used to post a new task.  

Login Activity:

	This module contains the code which allows the user to log in to the app. The will be presented a screen to enter the credentials and after the user enters the credentials, the app checks the credentials after retrieving data from the database. If the credentials are correct then the user is logged into the app and redirected to the Home Activity.

Register Activity:

	This module contains the code which allows a new person to register as a new user. After the user enters his/her data the data is uploaded to the database and can be used later for login and other purposes.

Profile Activity:

	This module contains the code to update the data about the logged in user. It is like register activity but to update the data of user instead of creating a new user. We can even set a profile picture for the app.

4.1.3 Database Architecture

	The database used to store data in this project is firebase which is a NoSQL database. It stores data in the form of key-value pairs. The following figure show how data is stored in firebase realtime database.



																






	Figure 4.1.3.a						Figure 4.1.3.b

	Figure 4.1.3.1 shows that there are four children for the root node and each node is used to store different data which can be retrieved and used in the application as shown I Figure 4.1.3.b.
4.2 SYSTEM DIAGRAMS

4.2.1 Use Case Diagram:

	A use case diagram at its simplest is a representation of a user's interaction with the system that shows the relationship between the user and the different use cases in which the user is involved. A use case diagram can identify the different types of users of a system and the different use cases and will often be accompanied by other types of diagrams as well. The use cases are represented by either circles or ellipses.





















				Figure 4.2.1.a
4.2 DATA FLOW DIAGRAM:

	A data-flow diagram is a way of representing a flow of data through a process or a system (usually an information system). The DFD also provides information about the outputs and inputs of each entity and the process itself. A data-flow diagram has no control flow, there are no decision rules and no loops. Specific operations based on the data can be represented by a flowchart.


				Figure 4.2.2.


5. SOFTWARE ENVIRONMENT

5.1 ANDROID:

5.1.1 What is android?

	The Android operating system is the largest installed base among various mobile platforms across the globe. Hundreds of millions of mobile devices are powered by Android in more than 190 countries of the world. It conquered around 75% of the global market share by the end of 2020, and this trend is growing bigger every other day.
	
5.1.2 Features of android
	
•	Android Open Source Project so we can customize the OS based on our requirements.
•	Android supports different types of connectivity for GSM, CDMA, Wi-Fi, Bluetooth, etc. for telephonic conversation or data transfer.
•	Using wifi technology we can pair with other devices while playing games or using other applications.
•	It contains multiple APIs to support location-tracking services such as GPS.
•	Android supports multi-tasking means we can run multiple applications at a time and can switch in between them.
•	It provides support for virtual reality or 2D/3D Graphics.

	The latest android version released is android 11 and android 12 is on it’s way.

5.1.3 Android Architecture

	Android is an open source, Linux-based software stack created for a wide array of devices and form factors. The following diagram shows the major components of the Android platform.






















			Figure 5.1.2.a

Linux Kernel:
	The foundation of the Android platform is the Linux kernel. For example, the Android Runtime (ART) relies on the Linux kernel for underlying functionalities such as threading and low-level memory management.

Hardware Abstraction Layer(HAL):
	The hardware abstraction layer (HAL) provides standard interfaces that expose device hardware capabilities to the higher-level Java API framework.

Android Runtime:
	ART is written to run multiple virtual machines on low-memory devices by executing DEX files, a bytecode format designed specially for Android that's optimized for minimal memory footprint. Prior to Android version 5.0 (API level 21), Dalvik was the Android runtime.

Native C/C ++ Libraries:
	Many core Android system components and services, such as ART and HAL, are built from native code that require native libraries written in C and C++.

Java API Framework:
	The entire feature-set of the Android OS is available to you through APIs written in the Java language. These APIs form the building blocks you need to create Android apps.


System Apps:
	Android comes with a set of core apps like email, SMS messaging and more. The system apps function both as apps for users and to provide key capabilities that developers can access from their own app.

5.1.4 Android Studio Core Concepts

Activities: An Android activity is a GUI component. It corresponds roughly to a window in a desktop application.

Fragments: In Android a fragment is a fragment of a total user interface. A fragment typically only takes up part of the screen. Fragments are used inside activities. Fragments can be reused within different activities.

Views and ViewGroups: Views are the individual GUI elements, like a TextView displaying a text, a Button that users can click on etc. ViewGroups are containers for Views. A ViewGroup groups a collection of Views together.

Intents: Android intents are small objects that an activity can pass to the Android operating system, to tell the operating system that some other action or activity is required.

Services: Android services are background processes that can be executed on an Android device, even if no application is visible. Services do not need a user interface.


5.2 FIREBASE

5.2.1 Firebase Introduction
	Firebase is a product of Google which helps developers to build, manage, and grow their apps easily. It helps developers to build their apps faster and in a more secure way. No programming is required on the firebase side which makes it easy to use its features more efficiently. It provides services to android, ios, web, and unity. It provides cloud storage. It uses NoSQL for the database for the storage of data.

5.2.2 Firebase Features
	Firebase has several features that make this platform essential. These features include unlimited reporting, cloud messaging, authentication and hosting, etc.

Incredibly Built-In Analytics: The analytics dashboard is one of the best features of Firebase, which is equipped with. It is free and can report 500 event types, each with 25 attributes. The dashboard is top-notch for observing user behavior and measuring various user characteristics.

App Development Made Easy: With Firebase, we can focus our time and attention on developing the best possible applications for our business. The operation and internal functions are very solid. They have taken care of the Firebase Interface. We can spend more time in developing high-quality apps that users want to use.

Growth and User Engagement: One of the most important aspects of application development is being able to develop and engage with users over time. Firebase has a lot of built-in features, which ensures that it is exactly what we do.

6. SYSTEM IMPLEMENTATION

6.1 SOURCE CODE

MainActivity.java:


6.2 DATABASE IMPLEMENTATION

	The application uses firebase realtime database for implementing the backend.The Firebase Realtime Database is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. When you build cross-platform apps with our iOS, Android, and JavaScript SDKs, all of your clients share one Realtime Database instance and automatically receive updates with the newest data.
	The Firebase Realtime Database lets you build rich, collaborative applications by allowing secure access to the database directly from client-side code. Data is persisted locally, and even while offline, realtime events continue to fire, giving the end user a responsive experience. When the device regains connection, the Realtime Database synchronizes the local data changes with the remote updates that occurred while the client was offline, merging any conflicts automatically.
	The Realtime Database provides a flexible, expression-based rules language, called Firebase Realtime Database Security Rules, to define how your data should be structured and when data can be read from or written to. When integrated with Firebase Authentication, developers can define who has access to what data, and how they can access it.
	The Realtime Database is a NoSQL database and as such has different optimizations and functionality compared to a relational database. The Realtime Database API is designed to only allow operations that can be executed quickly. This enables you to build a great realtime experience that can serve millions of users without compromising on responsiveness. Because of this, it is important to think about how users need to access your data and then structure it accordingly.

7. SYSTEM TESTING

7.1 UNIT TESTING:
	In unit testing, various modules have been tested individually. This has been done manually to test if the expected result is actually seen on the screen. For example, test cases are made for login page and register page to check if the data is being retrieved form the database corrrectly and unit testing is done for the home fragment to check if the tasks are being show correctly. Unit testing is made for other modules in a similar fashion.

7.2 INTEGRATION TESTING:
	Integration testing is made to check integration between different modules. The integration testing is made for to check the integration between different fragments of home activity and between other activities and also between activities and fragments.

7.3 PERFORMANCE TESTING:
	Performance Testing is made to check overall  performance of the application. This testing is performed to check whether the application is responding to user actions or not and also whether giving correct response or not.
8. SAMPLE SCREENSHOTS


9.CONCLUSION

Our project is an Android Application which implements the concept of time banking in colleges. People can improve their relationships with each other and at the same time helping their friends or taking help from their friends. This project helps people build a healthy community while getting your work done instead of just using money to complete the work.
10.  REFERENCES

	https://developer.android.com
	https://en.wikipedia.org
	https://www.researchgate.net
