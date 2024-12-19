Welcome to the Campus_Resource_Locator wiki!

# Overview
The Campus Resource Locator app was developed to help students navigate the URI campus with ease. It provides building locations, a map interface powered by Google Maps, details about the resources available within buildings, events on campus through URI, and events that users can create. The app was developed by a team of four using FlutterFlow over a span of two months. To handle storing data and authentification, Firebase was used to work hand in hand with FlutterFlow. 

# Architecture
Purpose: The apps front end was developed using FlutterFlow which was perfect for handling all of the user interface, including buttons, art, or display adjustments. Firebase was used to handle the server side of the app, storing information on things like events and user logins, and handling authentification of these users. 

<img width="1393" alt="ArchPic" src="https://github.com/user-attachments/assets/ff85eadb-9221-42dc-92d7-4c35d86ed52c" />

Frontend Architecture
* Framework: FlutterFlow for rapid prototyping and design.

Key Components:
* Search Module
* Map Module
* Building Details Module

Backend Architecture
* Framework: Firebase

Key Components:
* Authentication
* Firestore Database
* Google Maps API Integration


# UX Flow
Purpose: The user experience flow is great on Campus Resource Locator. This is because there are big easy to read buttons to navigate throughout the app that make interaction very easy.  

Wireframe:


<img width="695" alt="appDrawing" src="https://github.com/user-attachments/assets/918a3756-557c-4054-b1f5-6b78c033581d" />


App Screen Flow:

<img width="257" alt="Flow" src="https://github.com/user-attachments/assets/aae3eb04-be50-4844-bc59-447f6b7c62b6" />


# Database Schema
Purpose: The Firestore database used in the app contains four collections. The collections are for users, events, locations, and ride which is map data. 

Database Diagram: 
<img width="1157" alt="Collections" src="https://github.com/user-attachments/assets/53207578-b7dd-4287-aa52-0415e8da9f25" />



Collections and Documents: Description of each collection and the structure of its documents.
Fields and Data Types: Details of the fields within each document, including data types and any relationships between collections.
JSON Schema. 305Soft standard JSON schema


# Metrics

# API Documentation

# Backend Services

# 
