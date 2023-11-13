Last updated November 13, 2023

The Mezzmo Movie Trailers Channel client is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.


### Command options

The Mezzmo Movie Trailers Channel has a small set of commands to operate the tool, download trailers, update your database and provide CSV output reports.

|       Command           |                   Function                                                                       |
|-------------------------|--------------------------------------------------------------------------------------------------|
| trailers now            | Checks for Now Playing movies                                                                    |
| trailers up             | Checks for Upcoming movies                                                                       |
| trailers pop            | Checks for Popular movies                                                                        | 
| trailers top            | Checks for Top Rated movies                                                                      |
| trailers all            | Checks for all for movie categories                                                              |
| clean category          | Clears trailer database info for movies by category and deletes downloaded trailer files         |   
| csv trailers            | Creates a CSV file with the trailer information in the Mezzmo Movie Trailers Channel             |
| csv history             | Creates a CSV file with the history information in the Mezzmo Movie Trailers Channel             |
| stats                   | Generates [summary statistics](https://user-images.githubusercontent.com/63779136/282326233-8b439fdf-6413-400d-9907-1bc877564d42.jpg) for trailers                                                        | 
| backup                  | Creates a time stamped file name backup of the Mezzmo Movie Trailers Channel database                   | 

<br>

**Example use**: 

movie_trailers.py trailers all <br>

<br>
    
### Recommended Usage Sequence

Most of the time you will simply use the "trailers all" command and the client will do the rest.  You will see [in the window](https://user-images.githubusercontent.com/63779136/282326524-ac32fab4-f944-4af0-be6f-ef0d9406b427.jpg) everything it is doing and you can view the logfile.txt file for [more details](https://user-images.githubusercontent.com/63779136/282326639-37cbecf7-b7ba-4edc-ae5a-bbde3a0203d3.jpg).  If you want to fully automate this, you can setup a Windows task schedule and have it run periodically.  If you do, I recommend once a day.   

The client will handle removing old trailers automatically based upon your configuration [file setting](https://github.com/Conceiva/MovieTrailer/wiki/Configuration-Settings#client-configuration-file).  The CSV commands can be helpful to see what trails are in the database or to get a history of what has previously been downloaded by the client.  You should never really have to touch the server after installation.  The Mezzmo Movie Trailers channel server software reads the database each time a client browses the Mezzmo server.  

A backup command is provided to make a backup of the database but if the database were to get corrupted or lost, the "trailers all" command would rebuild it.  You'd mainly lose the history information.  Note that the Mezzmo Movie Trailers Channel database is specific to this channel and is not associated with the larger Mezzmo or any other channel database.    

<br>
<br>
<br>






         