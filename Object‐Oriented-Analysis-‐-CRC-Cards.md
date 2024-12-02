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

We have not finished coding these sections, although these classes will likely be absorbed into UserModel

### **Entrant**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Join/leave waiting lists for events. <br> - Manage personal info (name, email, phone, profile picture). <br> - Upload, remove, use deterministic profile picture. <br> - Receive/manage notifications. <br> - Accept/decline invitations. <br> - View event details via QR codes. <br> - Device-based identification. | - Event <br> - NotificationSys <br> - QRCode |

### **Organizer**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create/manage events. <br> - Upload/update event posters. <br> - Generate/store QR codes. <br> - View/manage entrants on waiting lists. <br> - Set limits for entrants. <br> - Send notifications to entrants. <br> - Select/replace entrants for events. <br> - View selected, cancelled, and final attendees. | - Event <br> - NotificationSys <br> - QRCode <br> - Entrant <br> - Facility |

### **Admin**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Remove inappropriate events, profiles, images, facilities, hashed QR codes. <br> - Browse events, profiles, images. | - Event <br> - User <br> - Image <br> - QRCode <br> - Facility |

### **UserModel**

| **Responsibilities** | **Collaborators** |
|-|-|
| - General user class used to implement Entrant, Organizer, and Admin interfaces. <br> - Manage user authentication and registration. <br> - Manage account settings. <br> - Handle device-based identification. <br> - Ensure secure access without usernames/passwords <br> - Handles saving and updating the user document in firestore | - Entrant <br> - Organizer <br> - Admin <br> - AbstractModel <br> - AccountFragment <br> - AccountUserController <br> - MainActivity |

### **Event**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Store title and location of the event. <br> - Store cost, description, number of spots, and event type. <br> - Store poster image and QR code. <br> - Manage waiting list entrants. <br> - Generate a QR code for the event. | - Facility <br> - Organizer <br> - Entrant <br> - NotificationSys <br> - QRCode |

### **Facility**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Store name, address, and description. <br> - Store organizer info. <br> - Manage events taking place at this facility. <br> - Scan QR codes for events at the facility. | - Event <br> - Organizer <br> - QRCode |

### **NotificationSys**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Send notifications for event outcomes (selected, declined, replaced). <br> - Manage opt-in/opt-out preferences for notifications. | - Entrant <br> - Organizer <br> - Event |

### **QRCode**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Generate unique QR codes for events. <br> - Scan QR Code to bring you to the event <br> - Store/remove QR code data in database. | - Event <br> - Organizer <br> - Entrant <br> - Admin |

---

# **Controllers CRC Cards**

### **AccountUserController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Handles updates the user object coming from user actions on the account screen, including saving the user to Firestore (backend) | - AbstractController <br> - UserModel <br> - AccountFragment |

### **OrganizerController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage event creation, updates, and deletion.<br> - Generate and store event QR codes.<br> - View/manage waiting list and participants.<br> - Send notifications. <br> - Manage organizer profile. | - Event <br> - QRCode <br> - NotificationSys <br> - Organizer <br> - EventsView <br> - EventView <br> - AddEditDeleteEvent <br> - ProfileView <br> - AddEditDeleteProfile <br> - WaitingListView|

### **AdminController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Handle administrative tasks like removing events, profiles, and images.<br> - Browse the event and profile lists.<br> - Remove policy-violating content (QR codes, facilities). | - Event <br> - QRCode <br> - Facility <br> - Admin <br> - AdminDashboardView <br> - ProfilesView <br> - ProfileView <br> - AddEditDeleteProfileView <br> - EventsView <br> - AddEditDeleteEventView <br> - FacilitiesView <br> - FacilityView <br> - AddEditDeleteFacilityView <br> - QRCodeScanView |

### **EventController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage event life cycle (create, update, delete). <br> - Manage event details (availibility, join status, selection status) <br> - Handle event posters and waiting lists.<br> - Replace participants if they decline invitations. <br> - Cancel participant invitations. | - Event <br> - NotificationSys <br> - Entrant <br> - Organizer <br> - EventsView <br> - EventView <br> - AddEditDeleteEventView <br> - FacilityView <br> - ProfileView <br> - InvitationResponseFragment |

### **FacilityController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage facility life (create, update, delete). | - Facility <br> - Organizer <br> - FacilitiesView <br> - FacilityView <br> - AddEditDeleteFacilityView|

### **NotificationController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Send notifications for event status (selected, declined, replaced).<br> - Manage notification preferences. <br> - Allow users to opt in/out of receiving notifications. | - NotificationSys <br> - Entrant <br> - Organizer <br> - InvitationResponseFragment <br> - EventView |

### **QRCodeController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Generate and manage QR codes for events. <br> - Store and delete hashed QR codes.<br> - Handle QR code scanning for event sign-up. | - Event <br> - Entrant <br> - QRCode <br> - QRCodeScanView <br> - AddEditDeleteProfile |

### **SecurityController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Handle device-based identification and authentication. <br> - Ensure secure access for entrants without needing passwords. | - User <br> - ProfileView <br> - AddEditDeleteProfileView|

### **PhotoSelecterController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Handle picture selection for profile/ poster feilds. | - Entrant <br> - Event <br> - PhotoSelecterFragment |

### **MapController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage entrants locations in waiting list. <br> - Manage pin actions for map. | - Event <br> - Organizer <br> - MapView |

### **NavController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage navigation between views. | - User <br> - HomeView <br> - EventsView <br> -AdminDashboardView <br> - QRCodeScanView <br> - FacilitiesView <br> - MapView <br> - ProfileView <br> - ProfilesView |

---

# **Views CRC Cards**

### **HomeView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Displays events linked to user. | - User <br>  - Event <br> -QRCode <br> |

### **ProfilesView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display profiles. <br> - Allow updating profile details. | - Admin <br> - NotificationSys |

### **AccountView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Observes the UserModel, and updates when the model changes <br> - displays the current user info in the editable text fields | - UserModel <br> - AccountFragment <br> - AbstractView |

### **AddEditDeleteProfileView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display profile details. <br> - Add/Edit profile. <br> - Delete profile. | - Entrant <br> - Organizer |

### **PhotoSelecterFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display pictures for user to choose. | - Entrant <br> - Event |

### **InvitationResponseFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display event invitation status.<br> - Allow entrants to accept or decline invitations. | - Event <br> - Entrant |

### **EventsView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show a list of users events. <br> - Display event statistics, waiting lists. | - Event <br> - Entrant <br> - Organizer |

### **EventView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display event details. <br> - Show event poster and description. | - Event <br> - Organizer <br> - QRCode |

### **AddEditDeleteEventView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display event details. <br> - Add/Edit events. <br> - Delete Events. | - Event |

### **AdminDashboardView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display list of all events, profiles, and images. | - Event <br> - User |

### **FacilitiesView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display facility loction and number of active events. | - Facility |

### **FacilityView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display facility details and events. | - Facility <br> - Event |

### **AddEditDeleteFacilityView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display facility details. <br> - Add/Edit facility. <br> - Delete facility. | - Facility |

### **MapView**

| **Responsibilities** | **Collaborators** |
|-|-|
|- Disply maps of entrant sign-ups  for event | - Event <br> - Entrant <br> - Organizer |

### **QRCodeScanView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Interface for scanning QR codes to view event details or sign up. <br> - Display QRCodes for event | - QRCode <br> - Event |

---

# **Activity Classes**

### **MainActivity**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Creates the navigation bar based on the user type given the device ID <br> - Initialize all different fragments | - HomeFragment <br> - CameraFragment <br> - FacilityFragment <br> - AccountFragment <br> - BrowseEventsFragment <br> - BrowseProfilesFragment <br> - BrowseFacilitiesFragment <br> - AdminAndUserFragment |

# **Fragment Classes**

### **HomeFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Displays the users events | - UserModel <br> - Event |

### **CameraFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - User the device camera to scan QR codes | - Event <br> - EventsView |

### **FacilityFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for creating and managing a facility (name and address) <br> - Fetch the facility from firestore and populate fields if one exists | - FacilityModel <br> - FacilityView <br> - FacilityController |

### **AccountFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for creating and managing an account (name, email, phone, image) <br> - Fetch the user from firestore and populate the fields if it exists <br> - Provide the user with a way to edit the fields and save the user and image | - UserModel <br> - AccountView <br> - AccountUserModel <br> - FirebaseStorageHelper |

### **AdminAndUserFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for accessing different admin browsing abilities if also an entrant | - UserModel <br> - BrowseEventsFragment <br> - BrowseProfilesFragment <br> - BrowseFacilitiesFragment |

### **BrowseEventsFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for an admin to browse all events | - Event <br> - MangeEventFragment |

### **BrowseProfilesFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for admin to browse all profiles | - UserModel <br> - MangeUserFragment |

### **BrowseFacilitiesFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for admin to browse all facilities | - FaciltyModel <br> - ManageFacilityFragment |

### **ManageFacilityFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for admin to manage a facility| - FaciltyModel |

### **ManageEventFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for admin to manage an event | - Event |

### **ManageUserFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Screen for admin to manage a user | - UserModel|

# **Other Classes**

### **FirebaseStorageHelper**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Upload an image to firebase | -  |
