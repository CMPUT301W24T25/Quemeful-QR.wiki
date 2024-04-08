# Project Part 2

## Firebase
| Responsibilities           | Collaborator           |
|--------------------------|----------------|
| Stores event details     | Organizer      |
| Stores attendee lists    | Attendee       |
| Store User data          | Administrator  |            
|                          | Event          |

## QR Code Scanner
| Responsibilities    | Collaborators  |
|---------------------|----------------|
| Scan QR code        |  Attendee  |
| Check in Attendee   |Event       |
|                     |Firebase    |

## Event
| Responsibilities    | Collaborators  |
|---------------------|----------------|
| Generate QR code    | Organizer      |
| Maintain attendee list | Attendee    |
| Track real-time attendance | Firebase  |
|                     | Event Manager |

## Profile Manager
| Responsibilities        | Collaborators |
|-------------------------|---------------|
| Manage attendee profiles| Attendee      |
| Upload profile          | Firebase      |
| Generate profile        |               |

## Notification Sender
| Responsibilities                      | Collaborators |
|---------------------------------------|---------------|
| Send notifications to event attendees | Event         |
|                                       |  Attendee     |
|                                       |  Organizer    |

## Attendee
| Responsibilities                      | Collaborators        |
|---------------------------------------|----------------------|
| Scan QR code to check-in to events    | Organizer |
| Upload profile picture                | QR Code Scanner |
| Receive push notifications            | Firebase |
| View event details                    | Event     |
| Generate default profile picture      | Profile Manager      |
| Access app without login              |                      |

## Event Manager
| Responsibilities             | Collaborators  |
|------------------------------|----------------|
| Create, modify, and delete events | Organizer |
| Manage event details         | Event|
|                              |  Firebase |

##  Poster Uploader
| Responsibilities | collaborators |  
| ------------------------ | ------------- | 
| Upload event posters  | Event            | 
|                       | Oganizer         |  
|                       | Firebase         |  

## Administrator
| Responsibilities        | Collaborators      |
|-------------------------|--------------------|
| Remove events           | Event              |
| Remove user profiles    | Attendee           |
| Remove uploaded images  | Firebase           |
| Browse events           |  Organizer         |
| Browse user profiles    |                    |
| Browse uploaded images  |                    |

## Organizer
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

##  Check In Tracker
| Responsibilities        | Collaborators  |
|-------------------------|----------------|
| Track real-time attendance | Event         |
|                         | Organizer     |
|                         | Firebase      |

## QR Code Generator
| Responsibilities        | Collaborators  |
|-------------------------|----------------|
| Generate unique QR codes | Event         |
|                         | Organizer     |
|                         |      |

## Attendee Details
| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Display the map where attendees are checking in       | Attendee |
| Count the number of times an attendee has checked in  | Organizer |
|  Check Geolocation for event check-in                 | Event |
|                                                       |  Firebase  |



# Project Part 4

##  AdminDashboardAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fills recycler view with all profiles | Firebase |
| Deletes profile pictures and updates view | ViewHolder |
| Deletes profiles and updates view | AdminDashboardFragment |
| Keeps count of profiles in view | Profile |

##  AdminDashboardFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Instanstiates recycler view of profiles | Firebase |
| Calls on adapter to fill and update view | AdminDashboardAdapter |
| Fetches profiles/users from database | Profile |

##  AdminEventAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fills recycler view with all events | Firebase |
| Deletes event posters and updates view | ViewHolder |
| Deletes events and updates view | AdminEventFragment |
|  | Event |

##  AdminEventDetailsActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Presents all details regarding event from database | Firebase |
| Fetches event ID from event fragment | AdminEventFragment |

##  AdminEventFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Instanstiates recycler view of events | Firebase |
| Calls on adapter to fill and update view | AdminEventAdapter |
| Fetches events from database |  |

##  Announcement
| Responsibilities | Collaborators  |
|------------------|----------------|
| Get Title and Description about an announcement from user deligate sending notification work to sendNotification to send notification and work with FirebaseFirestore to save the notification in database to view all announcements in case if user missed a notification  | SendNotification |
| Go back to AttendeeList  | FirebaseFirestore |

##  Attendee
| Responsibilities | Collaborators  |
|------------------|----------------|
| Store all details related to attendee such as name and number of times checked in to an event | AttendeeAdapter |

##  AttendeeAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Set correct text for attendee name and number of times attendee checked in | FirebaseFirestore |
| Use FirebaseFirestore to retrieve data from database to get correct details about attendee from EventID | Attendee |
| Creates list of attendees | AttendeeList |
| Displays the all attendees signed up for an event | ViewAttendee |

##  AttendeeMapPin
| Responsibilities | Collaborators  |
|------------------|----------------|
| Stores attributes for map pin specifically for attendees | MapActivity |
| Displays the map to user | EventDetailsActivity |

##  AttendeesList
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflate fragment_list_of_attendees to attach java class to the layout | FirebaseFirestore |
| collaborate with AttendeeAdapter to show list of attendees  | AttendeeAdapter |
| incorporate swipe to reload to show latest updates for attendees | AdminEventDetailsActivity |
| work with appropirate fragments/Activities to go and from AttendesList | EventDetilasActivity |
| Change the current fragment fro AttendeesList to Announcement | Announcement |

##  CalendarFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Displays calendar on the events page for attendee to view a list of events | Events |

##  CreateNewEventActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Prompts user dialog to set event dates | DatePickerFragment |
| Prompts user dialog to set event times | TimePickerFragment |
| Used to add the newly created event with associated event details as parameters to the firebase | EventHelper |
| Allows user to see the event location in the map | MapActivity |
| Allows user to reuse an existing QR code for any event check-in | ReuseQRCodeActvity |
| Allows user to limit the number of attendees who can sign up for an event | LimitAttendeeDialogFragment |
| Allows user to generate a unique QR code for attendee check-in to events | GenerateNewQRActivity |
| Uploads event details to firebase | FirebaseFirestore |

##  DatePickerFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to pick a date for event start and ending from a calendar dialog prompt | CreateNewEventActivity |


##  DateUtils
| Responsibilities | Collaborators  |
|------------------|----------------|
| Custom made class to store Date related methods | Home |
| Converts dates of String type to Date type |
| Checks if given date is today or not |


##  EditProfileActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to edit profile picture, first/last name, home page link, phone number and bio | Profile |
| Enables saving to firebase | firebase |


##  EventAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflates recycler view for events | Firebase |
| Keeps track of count of events in view | EventHelper |
|  | EventFragment |

##  EventClickListenerInterface
| Responsibilities | Collaborators  |
|------------------|----------------|
| Sets on click listener for given event | Event |
| Called on by all methods dealing with events | EventHelper |

##  EventDetailsActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fetches details for given event from database | FirebaseFirestore |
| Adjusts UI depending on user status (organizer/attendees) | EventHelper |
| Allows organizers to see promotional QR code + attendees + milestones for their own events | Home |
| Allows users to sign up and check in to events by scanning a QR code | ScanQRActivity |
| Allows user to generate a unique event promotional QR code that on scanning displays event details | EventPromotionActivity |
| Allows users to see event locations in the map | MapActivity |

##  EventFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fetches events and their details | Home |
| Fetches events for selected date | EventHelper |

##  EventHelper
| Responsibilities | Collaborators  |
|------------------|----------------|
| Sets and gets all information pertaining to event | All classes with "Event" in it |

##  EventMapPin
| Responsibilities | Collaborators  |
|------------------|----------------|
| Stores attributes for map pin specifically for events | MapActivity |
| Displays the map to the user | EventDetailsActivity |

##  EventPromotionActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fetches event from database | FirebaseFirestore |
| Allows organizer to create and share a unique event promotional QR code | GeneratePromotionalQRCodeActivity |
| Used to fetch the event details to be displayed on scanning the QR code | EventHelper |
| Allows user to share the promotional QR code image via different apps | ShareQRCodeActivity |

##  Events
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to create a new event | CreateNewEventActivity |
| Allows user to see the calendar for the events | CalendarFragment |

##  EventsTodayAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fetches events from firebase | Firebase |
| Fills recycler view for events occurring today | Home |
| Allows administrators to delete event poster or event | ViewHolder |
| Keeps track of count of events today | EventHelper |

##  GenerateNewQRActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to generate a unique QR code for attendee check-in | CreateNewEventActivity |
| Uploads the generated unique attendee check-in QR codes as images in the firebase storage | FirebaseStorage |
| Adds the generated unique attendee check-in QR codes as a field to the associated event in firebase database | FirebaseFirestore |

##  GeneratePromotionalQRCodeActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to generate a unique promotional QR code and to share QR code Image | EventPromotionActivity |
| Uploads the generated unique promotional QR codes as images in the firebase storage | FirebaseStorage |
| Adds the generated unique promotional QR codes as a field to the associated event in firebase database | FirebaseFirestore |

##  Home
| Responsibilities | Collaborators  |
|------------------|----------------|
| Displays all events on the dashboard | EventDetailsActivity |
| Organizes layout by date (today and upcoming events) | Events |
| When event is clicked, goes to event details | EventsTodayAdapter |


##  MainActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Randomly generates user name and profile based on meaningful attributes | Firebase |
| Sets up databse | Home |
| Initializes navigation bar | AdminDashboardFragment |
| Navigates to events, create event, and profile page for non-admin users | Events |
| Navigates to profiles, events, and profile page for admin | Profile |
| Loads new fragments into fragment container | Fragment |
| Saves information to internal storage |  |

##  MapActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Displays map | CreateEventActivity |
| Enables user to search for an address when creating event | AttendeeMapPin |
| Finds user location |  |
| Gets address from touching a point in the map |  |

##  MilestoneFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Work with Milestone Adapter and infalte fragment_milstonesto show correct milestones| MilestoneAdapter |

##  MilestoneAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Work with milestoneFragment and with EventDetailsActivity to show all milestones correctly in EventDetailsActivity | MilestoneFragment|
|  | EventDetailsActivity |

##  Notification
| Responsibilities | Collaborators  |
|------------------|----------------|
| Notification class to hold Event poster, Notification title, body and date_time | NotificationAdapter |
| Work with NotificationAdapter and ShowNotificationsActivity to fill out all notifications in ShowNotificationsActivity | ShowNotificationsActivity |

##  NotificationAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflate fragment_show_notifications to show each notification in ShowNotificationActivity by filling out each individual notification | ShowNotificationActivity   |
| Use Notification class to fill out each notification properly  | Notifications  |

##  Profile
| Responsibilities | Collaborators  |
|------------------|----------------|
| Displays user profile picture, name, home page, contact info, and bio | EditProfileActivity |
| Enables user to change location permissions | Notifications |
| Contains a link to view notifications page |  |
| Contains link to edit profile information |  |

##  RecieveNotifications
| Responsibilities | Collaborators  |
|------------------|----------------|
| Work with GoogleServices and Firebase Cloud Messaging (FCM) to receive notification and parse all the data to build Notification when the app is open | Firebase Cloud Messaging (FCM) |
| Work with AndroidManifest to open the ShowNotificationActivity when clicked on the notification | AndroidManifest  |
| Inflate R.layout.notification |  |

##  ReuseQRCodeActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to use existing QR code for attendee check-in through reuse button | CreateNewEventActivity |
| Fetches all attendee check-in QR codes stored in the firebase | FirebaseFirestore |
| Prompts user to pick an existing QR code from the pop up fragment | ReuseQRCodeFragment |
| Creates the pop up fragment using custom adapter | ReuseQRCodeAdapter |

##  ReuseQRCodeAdapter
| Responsibilities | Collaborators  |
|------------------|----------------|
| Fetches all attendee check-in QR codes stored in the firebase | FirebaseFirestore |
| Prompts user to pick an existing QR code from the pop up fragment | ReuseQRCodeFragment |
| Displays the QR code image to the user to enable scanning | ReuseQRCodeActivity |

##  ReuseQRCodeFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to trigger this fragment on button click in CreateNewEventActivity class  | CreateNewEventActivity |
| Creates the pop up fragment using custom adapter | ReuseQRCodeAdapter |



##  ScanQRActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to scan a QR code and display the event details on result | ViewEventActivity |

##  SendNotification
| Responsibilities | Collaborators  |
|------------------|----------------|
| Send Notification to given device or topic | FirebaseFirestore |
| Get authorization key from FirebaseFirestore | OkHttpClient |
| Use FCM (Firebase cloud messaging) to send notification using OkHttpClient | FirebaseMessaging (FCM) |
| Collaborate with other classes to send notification | Announcement |
| | EventDetailsActivity |

##  ShareQRCodeActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to share an existing unique event promotional QR code image to other apps | EventPromotionActivity |
| Allows user to share a newly generated unique event promotional QR code image to other apps | GeneratePromotionalQRCodeActivity |
| Fetches existing unique event promotional QR code from firebase storage | FirebaseStorage |

##  ShowNotificationsActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflate fragment_show_notifications_list to show all notifications stored in FirebaseFirestore for all events subscribed by using NotificationAdapter to fill out each notification |FirebaseFirestore |
| Work with AndroidManifest and Receivenotification to open ShowNotificationsActivity when clicked on notification | AndroidManifest |
| Work with profile to open ShowNotificationsActivity to show notification and go back to previous page | Receivenotification  |
| | profile |

##  TimePickerFragment
| Responsibilities | Collaborators  |
|------------------|----------------|
| Allows user to pick a time for event start and ending from a clock dialog prompt | CreateNewEventActivity |

##  UserSettings
| Responsibilities | Collaborators  |
|------------------|----------------|
| Stores sharedPreferences | MapActivity |
| | EventDetailsActivity |
| | Profile |

##  ViewAttendee
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflate fragment view for attendee | AttendeeAdapter |

##  ViewEventActivity
| Responsibilities | Collaborators  |
|------------------|----------------|
| Sets the view once attendee checks into event as scanning result | EventHelper |
| Retrieves information about event from database | Firebase |

##  ViewReuseQRItems
| Responsibilities | Collaborators  |
|------------------|----------------|
| Inflate fragment view for reuse an existing check-in QR code | ReuseQRCodeAdapter |