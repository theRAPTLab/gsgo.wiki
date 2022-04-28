There are three key types of settings to configure:

* Locale -- Defines the transforms used to convert Pozyx and PTrack data for a particular location.  
* Local Settings -- Defines the file path of the local project folder, and Pozyx and PTrack server URLs.
* Local Assets -- Sets up the projects, project templates, and sprites that are available to load and run.


#### Locale

* Defines the Pozyx and PTrack transforms that map Pozyx/PTrack inputs into the game world, e.g. X-Scale, Y-Scale, Rotation, Offsets.

* Needs to be defined for every physical location.

* The currently selected `localeId` is saved in the browser's LocalStorage so that the locale is automatically read each time the browser is started.  

* You can select and change the locale via the "tracker" button on Main.

* This information is stored in the `dbinit-loki.json` database.

* Currently there is no UI for creating a new Locale. The easiest way to do this is to edit the `dbinit-loki.json` file.  See instructions for creating one in !150.

For more information, see [!150](https://gitlab.com/stepsys/gem-step/gsgo/-/merge_requests/150).


#### Local Settings

* Defines the server file path of the folder that contains the project and sprite data that should be made available to students (Local Assets).  

* Generally, you would update this whenever you switch classrooms/study groups.  The rationale for this design is that this enables us to show and hide projects for particular groups of participants.

* Also defines the MQTT (Pozyx) and PTrack server URLs.

* Generally you would only need to update the URLs if the Pozyx or PTrack servers change their IP addresses. 

See [Setup Local Settings](Developer/Setup-Local-Settings) for instructions.


#### Local Assets

* Defines the list of projects, templates, and sprites that are made available to users for loading and running.

* The default location of the Local Assets folder can be changed via Local Settings (see above).

See [Setup Local Assets](Developer/Setup-Local-Assets) for instructions.