# Models
### Event
| **Responsibilities** | **Collaborators** |
| - | - |
| Stores title | None |
| Stores location (facility) | Facility |
| Stores cost | Entrant |
| Stores description | Facility, Organizer|
| Stores number of spots | Organizer |
| Stores number of waiting list spots | |
| Stores poster image | Organizer |
| Stores QR code | QrCode |
| Can generate QR code | QrCode |
| Stores Entrants on the waiting list | Entrant, Organizer |
| Stores event type | Facility, Organizer |
| Provides getters and setters to access and update fields | |

### Entrant
| **Responsibilities** | **Collaborators** |
| - | - |
| Stores EntrantID | Event |
| Stores name | Event |
| Stores email | Event |
| Stores phone number | Event |
| Stores profile image | None |
| Provides getters and setters to access and update fields | |
| Can create profile picture from name | None |


### Facility
| **Responsibilities** | **Collaborators** |
| - | - |
| Stores name | Event |
| Stores address | Event |
| Stores description (maybe) |  |
| Stores image (maybe) | None |
| Stores organizer | Organizer |
| Stores all events at this location | Event |
| Provides getters and setters to access and update fields |  |
| Can provide a default image (maybe) |  |
| Can scan Qr Code for Events | QrCode |

### Admin
| **Responsibilities** | **Collaborators** |
| - | - |
| Extends Entrant class | Entrant |
| Extends organizer class | Organizer |

### Organizer
| **Responsibilities** | **Collaborators** |
| - | - |
| Extends Entrant class | Entrant |
| Creates a facility | Facility |
| Creates new events | Event |
| Generate QR code for event | QrCode |

### QrCode
| **Responsibilities** | **Collaborators** |
| - | - |
| Can be generated based on hash of an event | Event |
| Are scannable |  |
| Links to event description and poster | Event |
| Can be deleted |  |

# Controllers

# Views
### HomeView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### FindEventView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### EventView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### AccountView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### AddAccountView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### EditAccountView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### FacilitiesView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### ProfilesView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### AddEventView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### EditEventView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### AddFacilityView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### FacilityView
| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |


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



Controller | Responsibilities | Collaborators
-- | -- | --
EntrantController | - Handle entrant registration and waiting list management. - Accept/decline event invitations. - Update entrant profiles. - Handle QR code scanning for event details. | - EntrantModel  - EventModel  - NotificationSystem  - ProfileModel  - QRCodeManager
OrganizerController | - Manage event creation, updates, and deletion. - Generate and store event QR codes. - View/manage waiting list and participants. - Send notifications. | - EventModel  - QRCodeManager  - NotificationSystem  - EntrantModel  - ProfileModel
AdminController | - Handle administrative tasks like removing events, profiles, and images. - Browse the event and profile lists. - Remove policy-violating content (QR codes, facilities). | - EventModel  - ProfileModel  - QRCodeManager  - FacilityModel
EventController | - Manage event life cycle (create, update, delete). - Handle event posters and waiting lists. - Replace participants if they decline invitations. | - EventModel  - NotificationSystem  - EntrantModel
NotificationController | - Send notifications for event status (selected, declined, replaced). - Manage notification preferences. - Allow users to opt in/out of receiving notifications. | - NotificationSystem  - EntrantModel  - OrganizerModel
ProfileController | - Manage profile creation, updates, and picture management (upload, remove, generate deterministically). | - ProfileModel  - ImageManager
QRCodeController | - Generate and manage QR codes for events. - Store and delete hashed QR codes. - Handle QR code scanning for event sign-up. | - EventModel  - EntrantModel  - QRCodeManager
SecurityController | - Handle device-based identification and authentication. - Ensure secure access for entrants without needing passwords. | - EntrantModel  - SecurityModel
