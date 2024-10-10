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
| Notification preference | Notification |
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

### Notifaction

| **Responsibilities** | **Collaborators** |
| - | - |
| Send notification about lotery outcome | Event, Entrant, Organizer |
| Nofity entrants | Event, Entrant, Organizer |

# Controllers

### Eventcontroler

| **Responsibilities** | **Collaborators** |
| - | - |
| Stores Events | Event, FindEventView |
| Stores MyEvents | Event, HomeView |
| Search events | Event, FindEventView |
| View event | Event, EventView |
| Add/Edit Event  | Event, AddEventView, EditEventView |
| Add/Edit poster image | Event, AddEventView, EditEventView |
| Provides getters and setters to access and update fields | |

### Profilecontorler

| **Responsibilities** | **Collaborators** |
| - | - |
| View profile | Entrant, Orangizer, EventView |
| Store profiles | Entrant, Orangizer, ProfilesView |
| Stores MyEvents | Event, HomeView |
| Add/Edit profile  | Entrant, AddProfileView, EditProfileView |
| Add/Edit profile image | Entrant, AddProfileView, EditProfileView |
| Remove profile image | Entrant, AddProfileView, EditProfileView |
| Provides getters and setters to access and update fields | |

### Admincontorler

| **Responsibilities** | **Collaborators** |
| - | - |
| Store profiles | Entrant, Orangizer, ProfilesView |
|  |  |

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

### ProfileView

| **Responsibilities** | **Collaborators** |
| - | - |
|  |  |

### AddEditProfileView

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

### AddEditEventView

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
