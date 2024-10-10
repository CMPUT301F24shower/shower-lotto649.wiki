# CRC Cards in Table Format

| **Class**           | **Responsibilities**                                                                                                                                                     | **Collaborators**                                                                                                                                                           |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Entrant**         | - Join/leave waiting lists for events. <br> - Manage personal info (name, email, phone, profile picture). <br> - Upload, remove, use deterministic profile picture. <br> - Receive/manage notifications. <br> - Accept/decline invitations. <br> - View event details via QR codes. <br> - Device-based identification. | - Event Manager <br> - Notification System <br> - Profile Manager <br> - QR Code Manager <br> - Security Manager                                                           |
| **Organizer**       | - Create/manage events. <br> - Upload/update event posters. <br> - Generate/store QR codes. <br> - View/manage entrants on waiting lists. <br> - Set limits for entrants. <br> - Send notifications to entrants. <br> - Select/replace entrants for events. <br> - View selected, cancelled, and final attendees. | - Event Manager <br> - Notification System <br> - QR Code Manager <br> - Entrant <br> - Profile Manager <br> - Map/Location Service                                        |
| **Administrator**   | - Remove inappropriate events, profiles, images, facilities, hashed QR codes. <br> - Browse events, profiles, images.                                                       | - Event Manager <br> - Profile Manager <br> - Image Manager <br> - QR Code Manager <br> - Facility Manager                                                                  |
| **Event Manager**   | - Manage event creation, deletion, updates. <br> - Handle waiting lists, participant selection/replacement. <br> - Store event posters/media.                               | - Organizer <br> - Entrant <br> - Notification System <br> - QR Code Manager                                                                                               |
| **Notification System** | - Send notifications for event outcomes (selected, declined, replaced). <br> - Manage opt-in/opt-out preferences for notifications.                                      | - Entrant <br> - Organizer <br> - Event Manager                                                                                                                            |
| **Profile Manager** | - Manage entrant profiles (creation, updates, removal). <br> - Handle profile picture management (upload, remove, deterministic generation).                                 | - Entrant <br> - Administrator <br> - Image Manager                                                                                                                        |
| **QR Code Manager** | - Generate unique QR codes for events. <br> - Store/remove QR code data in database.                                                                                        | - Organizer <br> - Entrant <br> - Administrator                                                                                                                            |
| **Security Manager**| - Handle device-based identification for entrants. <br> - Ensure secure access without usernames/passwords.                                                                 | - Entrant <br> - Event Manager                                                                                                                                             |

---

# Recommendations and Focus Areas

| **Area**                    | **Focus**                                                                                                                                                                                                 |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Security & Authentication**| Ensure secure device-based identification for entrants (US 01.07.01). Protect data from vulnerabilities.                                                                                                 |
| **Notification Preferences** | Allow entrants to manage notification opt-in/out (US 01.04.03). Ensure organizers respect these preferences.                                                                                              |
| **Scalability of Event Management**| Handle large entrant numbers efficiently (US 02.03.01). Optimize waiting list management and real-time notifications.                                                                                   |
| **Profile Data Management**  | Maintain consistency in profile updates, especially for optional phone numbers and deterministic profile picture generation (US 01.03.03).                                                                  |
| **Admin Control**            | Ensure clear guidelines for administrators when removing sensitive data (events, profiles, images, QR codes) to avoid accidental or malicious loss (US 03.x).                                              |


### **Controllers CRC Cards**

| **Controller**           | **Responsibilities**                                                                                                                                                          | **Collaborators**                                                                                                                        |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **EntrantController**     | - Handle entrant registration and waiting list management.<br> - Accept/decline event invitations.<br> - Update entrant profiles.<br> - Handle QR code scanning for event details. | - EntrantModel <br> - EventModel <br> - NotificationSystem <br> - ProfileModel <br> - QRCodeManager                                        |
| **OrganizerController**   | - Manage event creation, updates, and deletion.<br> - Generate and store event QR codes.<br> - View/manage waiting list and participants.<br> - Send notifications.            | - EventModel <br> - QRCodeManager <br> - NotificationSystem <br> - EntrantModel <br> - ProfileModel                                        |
| **AdminController**       | - Handle administrative tasks like removing events, profiles, and images.<br> - Browse the event and profile lists.<br> - Remove policy-violating content (QR codes, facilities). | - EventModel <br> - ProfileModel <br> - QRCodeManager <br> - FacilityModel                                                                |
| **EventController**       | - Manage event life cycle (create, update, delete).<br> - Handle event posters and waiting lists.<br> - Replace participants if they decline invitations.                        | - EventModel <br> - NotificationSystem <br> - EntrantModel                                                                                |
| **NotificationController**| - Send notifications for event status (selected, declined, replaced).<br> - Manage notification preferences.<br> - Allow users to opt in/out of receiving notifications.         | - NotificationSystem <br> - EntrantModel <br> - OrganizerModel                                                                            |
| **ProfileController**     | - Manage profile creation, updates, and picture management (upload, remove, generate deterministically).                                                                        | - ProfileModel <br> - ImageManager                                                                                                        |
| **QRCodeController**      | - Generate and manage QR codes for events.<br> - Store and delete hashed QR codes.<br> - Handle QR code scanning for event sign-up.                                            | - EventModel <br> - EntrantModel <br> - QRCodeManager                                                                                     |
| **SecurityController**    | - Handle device-based identification and authentication.<br> - Ensure secure access for entrants without needing passwords.                                                   | - EntrantModel <br> - SecurityModel                                                                                                       |

---

### **Views CRC Cards**

| **View**                   | **Responsibilities**                                                                                                                 | **Collaborators**                                                                                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| **EntrantProfileView**      | - Display entrant's personal information (name, email, phone, profile picture).<br> - Allow updating profile details.                | - EntrantModel <br> - ProfileModel                                                                                 |
| **EntrantWaitingListView**  | - Display waiting list for events.<br> - Allow entrants to join or leave the waiting list.                                             | - EventModel <br> - EntrantModel                                                                                   |
| **EventDetailsView**        | - Display event details after scanning a QR code.<br> - Show event poster and description.                                            | - EventModel <br> - QRCodeModel                                                                                    |
| **NotificationSettingsView**| - Display and manage notification preferences.<br> - Opt in/out of receiving notifications from organizers.                           | - NotificationModel                                                                                                 |
| **InvitationResponseView**  | - Display event invitation status.<br> - Allow entrants to accept or decline invitations.                                             | - EventModel <br> - EntrantModel                                                                                   |
| **OrganizerDashboardView**  | - Show a list of events created by the organizer.<br> - Display event statistics, waiting lists, and maps of entrant sign-ups.        | - EventModel <br> - OrganizerModel <br> - MapService                                                               |
| **AdminDashboardView**      | - Display list of all events, profiles, and images.<br> - Provide interface for removing inappropriate content (events, profiles).     | - EventModel <br> - ProfileModel                                                                                   |
| **QRCodeScanView**          | - Interface for scanning QR codes to view event details or sign up.                                                                   | - QRCodeManager <br> - EventModel                                                                                  |

---

### Additional Explanation

#### **Controllers**:
Controllers are responsible for handling requests from the user (such as joining an event, updating a profile, or generating a QR code). They collaborate with models (where the data is managed) to process the logic and instruct the appropriate view to render content.

- **EntrantController**: Manages all entrant-related actions such as joining/leaving waiting lists, updating profiles, and responding to invitations.
- **OrganizerController**: Handles the creation and management of events, viewing entrant lists, and sending notifications to entrants.
- **AdminController**: Provides administrative functionality like removing inappropriate events, profiles, and facilities.
- **NotificationController**: Manages notifications related to event participation and ensures entrants can manage their preferences.

#### **Views**:
Views are responsible for rendering the data to the users in a clear and interactive way.

- **EntrantProfileView**: Displays the entrant’s profile information and allows for updates.
- **EventDetailsView**: Shows detailed information about events, especially after scanning a QR code.
- **OrganizerDashboardView**: Provides a dashboard where organizers can manage events and see entrant data.
