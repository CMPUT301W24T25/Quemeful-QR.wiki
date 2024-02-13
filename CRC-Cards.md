# Firebase
| Responsibilities           | Collaborator           |
|--------------------------|----------------|
| Stores event details     | Organizer      |
| Stores attendee lists    | Attendee       |
| Store User data          | Administrator  |            
|                          | Event          |

# QR Code Scanner


| Responsibilities    | Collaborators  |
|---------------------|----------------|
| Scan QR code        |  Attendee  |
| Check in Attendee   |Event       |
|                     |Firebase    |


# Event

| Responsibilities    | Collaborators  |
|---------------------|----------------|
| Generate QR code    | Organizer      |
| Maintain attendee list | Attendee    |
| Track real-time attendance | Firebase  |
|                     | Event Manager |

# Profile Manager

| Responsibilities        | Collaborators |
|-------------------------|---------------|
| Manage attendee profiles| Attendee      |
| Upload profile          | Firebase      |
| Generate profile        |               |

# Notification Sender
| Responsibilities                      | Collaborators |
|---------------------------------------|---------------|
| Send notifications to event attendees | Event         |
|                                       |  Attendee     |
|                                       |  Organizer    |

# Attendee
| Responsibilities                      | Collaborators        |
|---------------------------------------|----------------------|
| Scan QR code to check-in to events    | Organizer |
| Upload profile picture                | QR Code Scanner |
| Receive push notifications            | Firebase |
| View event details                    | Event     |
| Generate default profile picture      | Profile Manager      |
| Access app without login              |                      |

# Event Manager

| Responsibilities             | Collaborators  |
|------------------------------|----------------|
| Create, modify, and delete events | Organizer |
| Manage event details         | Event|
|                              |  Firebase |

#  Poster Uploader

| Responsibilities | collaborators |  
| ------------------------ | ------------- | 
| Upload event posters  | Event            | 
|                       | Oganizer         |  
|                       | Firebase         |  

# Administrator

| Responsibilities        | Collaborators      |
|-------------------------|--------------------|
| Remove events           | Event              |
| Remove user profiles    | Attendee           |
| Remove uploaded images  | Firebase           |
| Browse events           |  Organizer         |
| Browse user profiles    |                    |
| Browse uploaded images  |                    |



# Organizer
 | Responsibilities                        | Collaborators          |
|-----------------------------------------|-------------------------|
| Create new events                       | QR Code Generator       |
| Generate unique QR codes for events     | Firebase                |
| Reuse QR code                           |    Attendee             |
| View attendee list                      | Attendee Details        |
| Send notifications to event attendees   | Notification Sender     |
| Upload event posters                    |                         |
| Track real-time attendance              |                         |
| Share event QR codes                    |                         |
| Generate promotion QR codes             |                         |


#  Check In Tracker
 | Responsibilities        | Collaborators  |
|-------------------------|----------------|
| Track real-time attendance | Event         |
|                         | Organizer     |
|                         | Firebase      |

# QR Code Generator

| Responsibilities        | Collaborators  |
|-------------------------|----------------|
| Generate unique QR codes | Event         |
|                         | Organizer     |
|                         |      |

#  Attendee Details

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Display the map where attendees are checking in       | Attendee |
| Count the number of times an attendee has checked in  | Organizer |
|  Check Geolocation for event check-in                 | Event |
|                                                       |  Firebase  |



