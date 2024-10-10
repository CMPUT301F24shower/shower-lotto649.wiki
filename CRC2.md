### **Models CRC Cards**

| **Class** | **Responsibilities** | **Collaborators** |
|-|-|-|
| **Entrant** | - Join/leave waiting lists for events. <br> - Manage personal info (name, email, phone, profile picture). <br> - Upload, remove, use deterministic profile picture. <br> - Receive/manage notifications. <br> - Accept/decline invitations. <br> - View event details via QR codes. <br> - Device-based identification. | - Event <br> - Notification System <br> - QR Code <br> - Security |
| **Organizer** | - Create/manage events. <br> - Upload/update event posters. <br> - Generate/store QR codes. <br> - View/manage entrants on waiting lists. <br> - Set limits for entrants. <br> - Send notifications to entrants. <br> - Select/replace entrants for events. <br> - View selected, cancelled, and final attendees. | - Event <br> - Notification System <br> - QR Code <br> - Entrant <br> - Facility |
| **Administrator** | - Remove inappropriate events, profiles, images, facilities, hashed QR codes. <br> - Browse events, profiles, images. | - Event <br> - Profile <br> - Image <br> - QR Code <br> - Facility |
| **Event** | - Store title and location of the event. <br> - Store cost, description, number of spots, and event type. <br> - Store poster image and QR code. <br> - Manage waiting list entrants. <br> - Generate a QR code for the event. | - Facility <br> - Organizer <br> - Entrant <br> - QRCode |
| **Facility** | - Store name, address, and description. <br> - Store organizer info. <br> - Manage events taking place at this facility. <br> - Scan QR codes for events at the facility. | - Event <br> - Organizer <br> - QR Code |
| **Event Manager** | - Manage event creation, deletion, updates. <br> - Handle waiting lists, participant selection/replacement. <br> - Store event posters/media. | - Organizer <br> - Entrant <br> - Notification System <br> - QR Code |
| **Notification System** | - Send notifications for event outcomes (selected, declined, replaced). <br> - Manage opt-in/opt-out preferences for notifications. | - Entrant <br> - Organizer <br> - Event |
| **QRCode** | - Generate unique QR codes for events. <br> - Scan QR Code to bring you to the event <br> - Store/remove QR code data in database. | - Event <br> - Organizer <br> - Entrant <br> - Administrator |
| **Security Manager**| - Handle device-based identification for entrants. <br> - Ensure secure access without usernames/passwords. | - Entrant <br> - Event |

---

### **Controllers CRC Cards**

| **Controller** | **Responsibilities** | **Collaborators** |
|-|-|-|
| **EntrantController** | - Handle entrant registration and waiting list management.<br> - Accept/decline event invitations.<br> - Update entrant profiles.<br> - Handle QR code scanning for event details. | - EntrantModel <br> - EventModel <br> - Notification System <br> - ProfileModel <br> - QRCode |
| **OrganizerController** | - Manage event creation, updates, and deletion.<br> - Generate and store event QR codes.<br> - View/manage waiting list and participants.<br> - Send notifications. | - EventModel <br> - QRCode <br> - Notification System <br> - EntrantModel <br> - ProfileModel |
| **AdminController** | - Handle administrative tasks like removing events, profiles, and images.<br> - Browse the event and profile lists.<br> - Remove policy-violating content (QR codes, facilities). | - EventModel <br> - ProfileModel <br> - QRCode <br> - FacilityModel |
| **EventController** | - Manage event life cycle (create, update, delete).<br> - Handle event posters and waiting lists.<br> - Replace participants if they decline invitations. | - EventModel <br> - Notification System <br> - EntrantModel |
| **NotificationController**| - Send notifications for event status (selected, declined, replaced).<br> - Manage notification preferences.<br> - Allow users to opt in/out of receiving notifications. | - Notification System <br> - EntrantModel <br> - OrganizerModel |
| **ProfileController** | - Manage profile creation, updates, and picture management (upload, remove, generate deterministically). | - ProfileModel <br> - Image |
| **QRCodeController** | - Generate and manage QR codes for events.<br> - Store and delete hashed QR codes.<br> - Handle QR code scanning for event sign-up. | - EventModel <br> - EntrantModel <br> - QRCode |
| **SecurityController** | - Handle device-based identification and authentication.<br> - Ensure secure access for entrants without needing passwords. | - EntrantModel <br> - SecurityModel |

---

### **Views CRC Cards**

| **View** | **Responsibilities** | **Collaborators** |
|-|-|-|
| **EntrantProfileView** | - Display entrant's personal information (name, email, phone, profile picture).<br> - Allow updating profile details. | - EntrantModel <br> - ProfileModel |
| **EntrantWaitingListView** | - Display waiting list for events.<br> - Allow entrants to join or leave the waiting list. | - EventModel <br> - EntrantModel |
| **EventDetailsView** | - Display event details after scanning a QR code.<br> - Show event poster and description. | - EventModel <br> - QRCodeModel |
| **NotificationSettingsView**| - Display and manage notification preferences.<br> - Opt in/out of receiving notifications from organizers. | - NotificationModel |
| **InvitationResponseView** | - Display event invitation status.<br> - Allow entrants to accept or decline invitations. | - EventModel <br> - EntrantModel |
| **OrganizerDashboardView** | - Show a list of events created by the organizer.<br> - Display event statistics, waiting lists, and maps of entrant sign-ups. | - EventModel <br> - OrganizerModel <br> - MapService |
| **AdminDashboardView** | - Display list of all events, profiles, and images.<br> - Provide interface for removing inappropriate content (events, profiles). | - EventModel <br> - ProfileModel |
| **QRCodeScanView** | - Interface for scanning QR codes to view event details or sign up. | - QRCode <br> - EventModel |

---
