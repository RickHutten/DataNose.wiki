Proposal DataNose App
===
##Eigenschappen
- Mogelijkheid om in te loggen met je studentennummer, deze wordt onthouden en je kunt weer uitloggen
- Interface waarin de student haar/zijn rooster kan inzien
- Synchronisatie met de agenda in de telefoon (checkt voor updates)
- Notificaties kunnen worden weergegeven voordat je les begint

##Data
Er is OData feed beschikbaar waarbij er een XML bestand verkregen kan worden waarin het rooster staat. Deze moet geparsed worden voordat hij kan worden gebruikt. 

##Onderdelen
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


##Schets
![Schets](https://github.com/RickHutten/DataNose/blob/master/sketch_datanose.png)

##Screenshot
![](https://github.com/RickHutten/DataNose/blob/master/device-2015-01-09-115922.png)