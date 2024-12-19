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
Details of the fields within each document, including data types and any relationships between collections.

Events: Stores information on events. If the event is public, who is attending, who its created by, the date it was created, a description of the event, the image that was posted with the event, the location of it, and lastly the title of the event.

Locations: Store information on locations. The address of the location, the classes at that location, the coordinates, and the features the buildings have. 

Ride: Stores information on users location goals. It gets the users destination address as well as their destination location in coordinates. 

Users: Stors users information. It stores if the user is a manager, the time they created their account, their display name, email, major, their profile picture, and the events they saved.




JSON Schema. 305Soft standard JSON schema


# Metrics


#### **Metrics Description - HEART Framework**
The HEART framework is used to measure and improve the user experience through the following metrics:

1. **Happiness**  
   Users find the app helpful, fun, and easy to use.
   - **Leaving 4-5 stars**: Track user ratings in app stores or within the app.
   - **Leaving reviews**: Collect user feedback through review prompts.
   - **Re-using the app**: Monitor repeat engagement over time.
   - **Net Promoter Score (NPS)**: Survey users on how likely they are to recommend the app to other students.
   - **In-app user rating**: Include options for users to rate their experience on navigation, resource locating, and event discovery.
   - **Comments and feedback**: Collect user reviews through in-app surveys.

2. **Engagement**  
   Users enjoy app content and keep engaging with it.
   - **Using the app**: Measure overall usage trends.
   - **Amount of searches**: Track how many searches are performed daily.
   - **Daily Active Users (DAU)**: Monitor the number of unique users interacting with the app daily.
   - **Session length**: Measure the average duration of user sessions.
   - **Event interaction rate**: Track how often users view or add events and search for campus resources.

3. **Adoption**  
   New users see the value in the product or a new feature.
   - **Number of new users**: Count the weekly registrations and profile creations.
   - **First-time feature usage**: Measure how often new users interact with features like resource searches or event additions in their first week.
   - **Profile creation rate**: Track the percentage of new users who complete their profile setup.

4. **Retention**  
   Users keep coming back to the app to complete key actions.
   - **Returning users**: Measure the frequency of app re-usage.
   - **Retention rate**: Monitor the percentage of users returning within 1 week, 1 month, and 3 months.
   - **Frequency of returning users**: Track how often users revisit to interact with resources or view events.
   - **User churn rate**: Measure the percentage of users who stop using the app over time.

5. **Task Success**  
   Users complete their goals quickly and easily.
   - **Completion rate**: Measure how often users successfully navigate to a campus resource, add an event, or view event details.
   - **Error rate**: Track instances where users abandon tasks or encounter issues.
   - **Time on task**: Measure the average time taken to complete key tasks like finding a resource or adding an event.


# API Documentation
<h4><strong>Purpose</strong></h4>
<p>This section documents the Web APIs and custom cloud functions used by the app. It includes endpoints, request methods, data formats, and authentication mechanisms.</p>
<hr>
<h4><strong>API Endpoints</strong></h4>

Endpoint | Method | Description
-- | -- | --
/createGoogleMapsLink | Custom Function | Generates a Google Maps link for navigation with a polyline and step-by-step directions based on the user's location and a list of destination coordinates.
/uploadBuildingsCSV | POST | Accepts a .csv file containing building information (name, coordinates, description) for batch upload to the database.


<hr>
<h4><strong>Request and Response Formats</strong></h4>
<h5><strong>1. <code inline="">createGoogleMapsLink</code></strong></h5>
<ul>
<li>
<p><strong>Purpose</strong>: Generate a Google Maps link with directions between user location and multiple destinations.</p>
</li>
<li>
<p><strong>Request Format</strong>:<br>
<strong>Headers</strong>:</p>
<ul>
<li><code inline="">Content-Type</code>: <code inline="">application/json</code></li>
</ul>
<p><strong>Body</strong>:</p>
<pre><code class="language-json">{
  "from": "LatLng(lat: 41.7974821, lng: -71.4388301)",  
  "to": ["Building1LatLng", "Building2LatLng"]  
}
</code></pre>
</li>
<li>
<p><strong>Response Format</strong>:</p>
<pre><code class="language-json">{
  "googleMapsLink": "https://www.google.com/maps/dir/41.7974821,-71.4388301/Building1LatLng/Building2LatLng"
}
</code></pre>
</li>
</ul>
<h5><strong>2. <code inline="">uploadBuildingsCSV</code></strong></h5>
<ul>
<li>
<p><strong>Purpose</strong>: Upload a <code inline="">.csv</code> file containing building details.</p>
</li>
<li>
<p><strong>Request Format</strong>:<br>
<strong>Headers</strong>:</p>
<ul>
<li><code inline="">Content-Type</code>: <code inline="">multipart/form-data</code></li>
</ul>
<p><strong>Body</strong>:</p>
<ul>
<li>File: <code inline="">.csv</code> containing fields (<code inline="">Building Name</code>, <code inline="">Latitude</code>, <code inline="">Longitude</code>, <code inline="">Description</code>)</li>
</ul>
</li>
<li>
<p><strong>Response Format</strong>:</p>
<pre><code class="language-json">{
  "status": "success",
  "uploadedCount": 25,
  "errors": []
}
</code></pre>
</li>
</ul>
<hr>
<h4><strong>Authentication</strong></h4>
<p>The app uses Firebase Authentication to manage user sessions and API access.</p>
<ul>
<li>
<p><strong>Mechanism</strong>:<br>
Users must sign in through Firebase Authentication. Upon sign-in, an authenticated session is established.</p>
</li>
<li>
<p><strong>Custom Function (<code inline="">createGoogleMapsLink</code>)</strong>:<br>
This function uses location data provided by authenticated users and does not require additional API keys since the Google Maps widget in FlutterFlow handles map rendering.</p>
</li>
</ul>
<hr>
<h4><strong>Custom Function: <code inline="">createGoogleMapsLink</code></strong></h4>
<pre><code class="language-dart">String? createGoogleMapsLink(
  String from,
  List&lt;String&gt; to,
) {
  // Ensure input validation
  if (from.isEmpty || to.isEmpty) {
    return null;
  }

  // Extract latitude and longitude from the 'from' location string
  RegExp regExp = RegExp(r"lat: (-?\d+\.\d+), lng: (-?\d+\.\d+)");
  final match = regExp.firstMatch(from);
  if (match == null) {
    return null;
  }

  // Extract latitude and longitude values
  String lat = match.group(1)!;
  String lng = match.group(2)!;

  // Construct the Google Maps URL
  String googleMapsLink = 'https://www.google.com/maps/dir/$lat,$lng/';
  for (int i = 0; i &lt; to.length; i++) {
    googleMapsLink += to[i];
    if (i &lt; to.length - 1) {
      googleMapsLink += '/';
    }
  }

  return googleMapsLink;
}
</code></pre>

# Backend Services

# 
