# Models
### Event
| **Responsibilities** | **Collaborators** |
| - | - |
| Stores title | None |
| Stores location (facility) | Facility |
| Stores cost | User |
| Stores description | Facility, Organizer|
| Stores number of spots | Organizer |
| Stores number of waiting list spots | |
| Stores poster image | Organizer |
| Stores QR code | QrCode |
| Can generate QR code | QrCode |
| Stores users on the waiting list | User, Organizer |
| Stores event type | Facility, Organizer |
| Provides getters and setters to access and update fields | |

### User
| **Responsibilities** | **Collaborators** |
| -| - |
| Stores userID | Event |
| Stores name | Event |
| Stores email | Event |
| Stores phone number | Event |
| Stores profile image | None |
| Provides getters and setters to access and update fields | |
| Can create profile picture from name | None |

### Facility
| **Responsibilities** | **Collaborators** |
| -| - |
| Stores name | Event |
| Stores address | Event |
| Stores description (maybe) |  |
| Stores image (maybe) | None |
| Stores organizer | Organizer |
| Stores all events at this location | Event |
| Provides getters and setters to access and update fields |  |
| Can provide a default image (maybe) |  |

### Admin
| **Responsibilities** | **Collaborators** |
| -| - |
| Extends user class | User |
| Extends organizer class | Organizer |

### Organizer
| **Responsibilities** | **Collaborators** |
| -| - |
| Extends user class | User |
| Creates a facility | Facility |
| Creates new events |  |
| Generate QR code for event |  |

### QrCode
| **Responsibilities** | **Collaborators** |
| -| - |
| Can be generated based on hash of an event | Event |
| Are scannable |  |
| Links to event description and poster |  |
| Can be deleted |  |

# Controllers

# Views
### HomeView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### FindEventView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### EventView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### AccountView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### AddAccountView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### EditAccountView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### FacilitiesView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### ProfilesView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### AddEventView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### EditEventView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### AddFacilityView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

### FacilityView
| **Responsibilities** | **Collaborators** |
| -| - |
|  |  |

