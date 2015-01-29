Proposal DataNose App
===
##Eigenschappen
- Mogelijkheid om in te loggen met je studentennummer, deze wordt onthouden en je kunt weer uitloggen
- Interface waarin de student haar/zijn rooster kan inzien
- Synchronisatie met de agenda in de telefoon (checkt voor updates)
- Notificaties kunnen worden weergegeven voordat je les begint

##Data
Er is OData feed beschikbaar waarbij er een XML bestand verkregen kan worden waarin het rooster staat. Deze moet geparsed worden voordat hij kan worden gebruikt. 

## Onderdelen
Deze app bestaat uit ruwweg zeven onderdelen. Die zijn als volgt:
- Een beginscherm waarin de gebruiker zijn/haar studentennummer in moet vullen. Dit nummer wordt opgeslagen zodat dit maar één keer gedaan hoeft te worden. De gebruiker moet ook uit kunnen loggen en weer terug komen in dit onderdeel.
- Een onderdeel dat verantwoordelijk is voor het downloaden en opslaan van de xml files
(classes en api's: HttpURLConnection)
- Er is een xml parser aanwezig. Deze parser zet de informatie van de xml file om in bruikbare data voor de rest van de app.
(classes en api's: SaxParser)
- Het hoofdscherm van de app bestaat uit een weergave van het rooster van de student. De gebruiker kan naar links en rechts swipen om naar een andere dag te gaan.
- Een scherm voor opties. In dit scherm wordt weergegeven de status/opties van de volgende twee onderdelen, namelijk:
- Synchronisatie: De mogelijkheid om de kalender te synchroniseren met de agenda van de gebruiker.
(classes en api's: CalendarContract)
- Notificaties: De mogelijkheid om een bepaalde tijd voor een les een notificatie te ontvangen waarin staat bij welk vak en ik welk lokaal de student verwacht wordt.
(classes en api's: Notification)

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

##Schets
![Schets](https://github.com/RickHutten/DataNose/blob/master/sketch_datanose.png)
