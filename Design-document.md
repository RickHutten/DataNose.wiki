Classes
===

- LoginActivity: Calls DataDownloadManager to download the xml file of the given student ID. Saves the student ID to a sharedPreferences file. Classes and API's: SharedPreferences, MaterialDesign (library).
    - backToBeginning: Function that sets the LoginActivity to the state in which it is created. This function is used when you want to go back to LoginActivity without making a new instance.
- DownloadXml: Given a url and filename, it downloads the file and saves it to the internal memory. Classes and API's: HttpURLConnection, AsyncTask.
    - No public methods
- DataDownloadManager: All downloading is handled by the DataDownloadManager. Everything may be subject to change if I succeed in downloading the files in JSON format or if I manage to download the iCalendar file (HUGE data processing load off my mind). Classes and API's: DownloadXml.
    - downloadWeekXml: Call DownloadXml to download the correct XML file given the student ID, week no., and academic year.
    - downloadYearXml: Calls DownloadXml multiple times to download the schedule of the entire year given the student ID and the academic year.
    - downloadCourseById: Calls DownloadXml to download the xml file for identifying course names.
    - downloadWhateverElseINeed: Not actual function name ofc. Work in progress.
- ParseXml: Parses the file with the given file name. Classes and API's: SAXParser (if xml).
    - parseWeekXml: Parses the week xml file.
    - parseCouseXml: Parses the course xml file.
    - parseWhateverElseINeed: ..
- ScheduleActivity: Shows the current day and the corresponding schedule. (Classes and API's: Calendar, ViewPager, Fragments, MaterialDesign (library)
    - Probably no public methods.
- SettingsActivity: Toggles and setters for the next two classes, synchronization and notifications. Classes and API's: SharedPreferences
- SyncCalendar: Syncs the data from the files in the background. Deletes old calendar items and sets the new ones. This process is repeated every x days. Classes and API's: CalendarContract, SharedPreferences, AsyncTask.
    - deleteAll: Deletes all the files created by the application.
    - setAll: Sets all the calendar items to the user's calendar.
    - setNotification: set a alarm for every event that triggers a notification
- NotifyUser: Notifies the user when a class is about to start x minutes before class. Classes and API's: Notification
    - setNotification: Sets a notification