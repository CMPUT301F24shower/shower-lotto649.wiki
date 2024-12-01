# **Abstract Classes**

### **AbstractController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface that contains the model it is controlling | - AbstractModel |

### **AbstractModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface for managing views that are observing a model <br> - Interface for updating those views | - AbstractView |

### **AbstractObservable**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface for the observer pattern to be observed | - AbstractObserver |

### **AbstractObserver**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface for the observer pattern to observe | - AbstractObservable |

### **AbstractView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface to observe a specific model | - AbstractModel |

---

# **Models CRC Cards**

### **Entrant**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Join/leave waiting lists for events. <br> - Manage personal info (name, email, phone, profile picture). <br> - Receive/manage notifications. <br> - Accept/decline invitations. <br> - View event details via QR codes. <br> - Device-based identification. | - EventModel <br> - NotificationSys <br> - QrCodeModel |

### **Organizer**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create/manage events. <br> - View/manage entrants on waiting lists. <br> - Set limits for entrants. <br> - Notify entrants. <br> - Generate QR codes for events. | - EventModel <br> - QrCodeModel <br> - FacilityModel |

### **Admin**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Remove inappropriate events or users. <br> - Moderate content (e.g., images, facilities). | - EventModel <br> - FacilityModel <br> - UserModel |

### **UserModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - General user class supporting Entrant, Organizer, and Admin roles. <br> - Manage user authentication and device-based identification. <br> - Handle Firestore integration for user data. | - Entrant <br> - Organizer <br> - Admin <br> - AbstractModel |

### **EventModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Store event details (title, location, description, poster, QR code). <br> - Manage waiting list and draw winners. <br> - Persist event data in Firestore. | - Organizer <br> - Entrant <br> - QrCodeModel <br> - FirebaseFirestore |

### **FacilityModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Store facility details (name, address). <br> - Link facilities with organizers. | - Organizer <br> - EventModel |

### **QrCodeModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Generate QR codes for events. <br> - Encode event or user-specific data. | - EventModel <br> - UserModel |

### **HomePageModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Fetch and display events for a specific organizer. <br> - Interact with Firestore to manage events. | - EventModel <br> - Organizer <br> - FirebaseFirestore |

---

# **Controllers CRC Cards**

### **AccountUserController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage user data updates, including name, email, phone, and profile image. <br> - Save user data to Firestore. <br> - Retrieve Firestore save status. | - AbstractController <br> - UserModel |

### **EventController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage updates to event properties (title, description, dates, capacity, etc.). <br> - Save or delete event data in Firestore. <br> - Notify the model of changes. | - EventModel <br> - AbstractController |

### **EventsController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage collections of events. <br> - Retrieve events created by the current user. <br> - Navigate to views for adding or editing events. | - HomePageModel <br> - EventModel <br> - EventFragment |

### **FacilityController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage updates to facility properties (name, address). <br> - Save facility data to Firestore. | - FacilityModel <br> - AbstractController |

---

# **Views CRC Cards**

### **CreateAccountView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Observe `UserModel` for changes. <br> - Update the `CreateAccountFragment` with user details whenever the model changes. | - UserModel <br> - CreateAccountFragment |

### **EventView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Observe `EventModel` for changes. <br> - Update the `EventFragment` with event details whenever the model changes. | - EventModel <br> - EventFragment |

### **AccountView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Observe `UserModel` for changes. <br> - Update the `AccountFragment` with user details whenever the model changes. | - UserModel <br> - AccountFragment |

### **FacilityView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Observe `FacilityModel` for changes. <br> - Update the `FacilityFragment` with facility details whenever the model changes. | - FacilityModel <br> - FacilityFragment |

___

## **Fragment CRC Cards**

### **AccountFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display and manage user account information (name, email, phone). <br> - Interact with Firestore for user data retrieval and updates. <br> - Handle image upload for profile pictures. | - AccountView <br> - UserModel <br> - AccountUserController <br> - FirebaseFirestore |

### **AdminAndUserFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Provide navigation for admin users to manage profiles, facilities, and events. <br> - Replace the current fragment with the selected browse fragment. | - BrowseProfilesFragment <br> - BrowseFacilitiesFragment <br> - BrowseEventsFragment |

### **AdminEventFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display details of a specific event for admins. <br> - Allow admins to delete the event, its image, and associated QR code. <br> - Retrieve event details from Firestore. | - EventModel <br> - FirestoreHelper <br> - FirebaseFirestore <br> - BrowseEventsFragment |

### **AdminFacilityFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display details of a specific facility for admins. <br> - Allow admins to delete the facility and its associated events. <br> - Retrieve facility details from Firestore. | - FacilityModel <br> - FirestoreHelper <br> - FirebaseFirestore <br> - BrowseFacilitiesFragment |

### **AdminProfileFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display user profile details for admin management. <br> - Allow admins to delete users and their associated images (if not an admin). <br> - Retrieve user profile details from Firestore. | - UserModel <br> - FirestoreHelper <br> - FirebaseFirestore <br> - BrowseProfilesFragment |

### **BrowseEventsFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a list of events for admin review. <br> - Navigate to detailed event view on selection. <br> - Continuously sync data with Firestore to keep the list updated. | - EventModel <br> - AdminEventFragment <br> - FirebaseFirestore |

### **BrowseFacilitiesFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a list of facilities for admin review. <br> - Navigate to detailed facility view on selection. <br> - Sync data with Firestore to keep the list updated. | - FacilityModel <br> - AdminFacilityFragment <br> - FirebaseFirestore |

### **BrowseProfilesFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a list of user profiles for admin review. <br> - Navigate to detailed profile view on selection. <br> - Sync data with Firestore to keep the list updated. | - UserModel <br> - AdminProfileFragment <br> - FirebaseFirestore |

### **CameraFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Placeholder for camera functionality. <br> - Potential to be removed as it contains no operational logic. | - None |

### **CreateAccountFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a form for account creation. <br> - Interact with Firestore for saving new user data. <br> - Handle profile image upload for the user. | - CreateAccountView <br> - AccountUserController <br> - FirebaseFirestore |

### **EventFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display detailed event information. <br> - Enable editing and saving event details to Firestore. <br> - Handle poster image uploads for events. <br> - Validate and update date/time fields. | - EventModel <br> - EventController <br> - QrCodeModel <br> - FirebaseFirestore |

### **FacilityFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display facility information. <br> - Enable creation or editing of facilities. <br> - Save facility details to Firestore. <br> - Validate input fields. | - FacilityModel <br> - FacilityController <br> - FacilityView <br> - FirebaseFirestore |

### **HomeFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display events created by the user in a list view. <br> - Provide a button to add new events. <br> - Ensure user and facility exist before allowing event creation. <br> - Fetch event details asynchronously. | - HomePageModel <br> - EventModel <br> - EventsController <br> - FirebaseFirestore |

### **JoinedEventsFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show events the user has joined in a list view. <br> - Provide navigation to detailed event views. <br> - Fetch event data from Firestore based on user signups. | - EventModel <br> - FirebaseFirestore |

### **JoinEventFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display selected event details. <br> - Allow users to join or leave the event’s waiting list. <br> - Ensure geo-location requirements are met. <br> - Update Firestore with sign-up details. | - EventModel <br> - FirebaseFirestore <br> - LocationManagerSingleton |

### **MapFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a map with markers for event-related coordinates. <br> - Update markers dynamically when data changes. <br> - Use bounding box zoom to fit all points. | - FirebaseFirestore <br> - EventModel <br> - LocationManagerSingleton |

### **OrganizerEventFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display details of an event created by the organizer. <br> - Provide options to choose winners, view waiting lists, and edit event details. <br> - Fetch and update event data from Firestore. | - EventModel <br> - WaitingListFragment <br> - WinnerListFragment <br> - FirebaseFirestore |

### **QrFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a generated QR code for an event. <br> - Handle navigation back to the home screen. <br> - Receive QR code image data via arguments. | - QrCodeModel |

### **WaitingListFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display the list of users on an event’s waiting list. <br> - Fetch and display user details from Firestore. <br> - Navigate to individual waiting list profile views. | - UserModel <br> - EventModel <br> - FirebaseFirestore |

### **WaitingListProfileFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a user’s detailed profile information. <br> - Allow removal of a user from the event’s waiting list. <br> - Fetch profile data and roles from Firestore. | - UserModel <br> - FirebaseFirestore |

### **WinnerListFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display the list of winners for an event. <br> - Fetch winner data from Firestore. <br> - Navigate to individual winner profile views. | - UserModel <br> - FirebaseFirestore |

### **WinnerListProfileFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display the detailed profile of a winner. <br> - Allow removal of the winner from the list. <br> - Fetch user details and roles from Firestore. | - UserModel <br> - FirebaseFirestore |

___

## **ArrayAdapter CRC Cards**

### **BrowseEventsArrayAdapter**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Adapt a list of `EventModel` objects to a ListView. <br> - Display event details including name, status, location, spots available, and description. <br> - Fetch and load event poster images from Firebase Storage. | - EventModel <br> - FirebaseStorage |

### **BrowseProfilesArrayAdapter**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Adapt a list of `UserModel` objects to a ListView. <br> - Display user details including name, email, and phone. <br> - Fetch and display user profile images from Firebase Storage. <br> - Display initials as placeholders if no image is available. | - UserModel <br> - FirebaseStorage |

### **BrowseFacilitiesArrayAdapter**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Adapt a list of `FacilityModel` objects to a ListView. <br> - Display facility details including name, address, and the number of open events. <br> - Provide placeholders for data not yet dynamically fetched. | - FacilityModel |

---

# **Other Classes**

### **FirestoreHelper**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage Firestore operations for events, users, facilities, and signups. <br> - Delete facilities, events, and associated data (posters, signups). <br> - Mark signups as deleted when an event is removed. | - FirebaseFirestore <br> - FirebaseStorage |

### **HomeTab**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a tab layout with "Created Events" and "Joined Events". <br> - Use `ViewPager2` to switch between fragments. <br> - Manage lifecycle of the adapter to avoid memory leaks. | - ViewPagerAdapter <br> - HomeFragment <br> - JoinedEventsFragment |

### **LocationManagerSingleton**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage location tracking state. <br> - Store and provide access to the current `GeoPoint`. <br> - Ensure proper initialization with context. | - GeoPoint |

### **MainActivity**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Serve as the entry point for the app. <br> - Implement a bottom navigation bar for fragment switching. <br> - Manage user permissions for notifications and location. <br> - Handle deep linking for QR code navigation. | - BottomNavigationView <br> - LocationManagerSingleton <br> - NotificationHelper <br> - FirebaseFirestore |

### **MyApp**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage the global state of the app. <br> - Provide a singleton instance for accessing shared resources like `UserModel`. <br> - Manage fragment transactions in the current activity. | - UserModel <br> - FragmentManager |

### **NotificationHelper**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Send notifications using the Android notification system. <br> - Create notification channels for compatibility with Android 8+ (Oreo). <br> - Handle permissions for notifications. | - NotificationManager <br> - NotificationManagerCompat |

### **ViewPagerAdapter**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Provide fragments for a `ViewPager2`. <br> - Manage navigation between "Created Events" and "Joined Events". | - HomeTab <br> - HomeFragment <br> - JoinedEventsFragment |

### **FirebaseStorageHelper**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Upload profile and poster images to Firebase Storage. <br> - Update Firestore with image URLs upon successful uploads. | - FirebaseStorage <br> - FirebaseFirestore |

---
