**B. Architecture**  

**Purpose:**  
Detail the structure and components of the app, both frontend and backend.  

**Architecture Diagram:**  
Visual representation of the system architecture, showing the interaction between different components. *(Insert diagram showcasing frontend interactions with Firebase for authentication and database operations, integration with Google Maps API, and user interface modules.)*  

**Frontend Architecture:**  
The frontend is designed entirely in **FlutterFlow**, enabling rapid development and seamless collaboration among team members. Key libraries and widgets are utilized for creating intuitive UI components, including search functionality, map views, and building details display.  

**Backend Architecture:**  
The backend uses **Firebase** for authentication and database operations. Firebase Authentication ensures secure access, while Firebase Realtime Database or Firestore stores building data, resources, and user-specific interactions. Third-party services like **Google Maps API** power location-based functionalities and navigation.  

**Key Components:**  
1. **Directory Module:**  
   - Provides functionality for users to find buildings.  

2. **Map Module:**  
   - Leverages **Google Maps API** to display buildings on a map.  
   - Includes routing and navigation options for selected locations.  

3. **Building Details Module:**  
   - Displays resources, departments, and facilities available in selected buildings.  
   - Provides additional details such as hours of operation or contact information.  

The architecture ensures a modular and scalable design to support future enhancements like event management and personalized notifications.  