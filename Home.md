# Welcome to the Mezzmo Movie Trailers Channel 2 wiki!

## A new client / server version of the Mezzmo Movie Trailers channel

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Movie Trailers Channel 2 is newer version of the original server based Mezzmo Move Trailers Channel plugin.  This new version is database driven, is much faster, provides for local high quality trailer downloads and many other unique features.  The client can run in a scheduled batch mode making this totally hands free.   

***

### What's New ?

Updated November 12, 2023

- v0.0.3 update released <br>
Fixed a bug where a You Tube trailer URL which started with http:// vs. https:// would cause an index out of range error. <br>




**Potential Upcoming Features**  <br>
* Identify and clean orphaned trailer files

***


### Features

* Read current You Tube movie trailer information from the Mezzmo database
* Movie trailers can be fetched by newest, oldest, movie name or movie number
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from You Tube and IMDB for local playback with daily limit setting
* Automatically normalize and trim the You Tube trailers names
* Detect You Tube trailers which cannot be downloaded and marks them "Bad"
* Automatically remove bad trailers from Mezzmo 
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Option to set the maximum duration of trailers
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for automatically [locking](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#metadata-locking) the Mezzmo metadata to avoid overriding trailer information
* Option for how many movies to check in each batch run of the Mezzmo Trailer Checker
* Option to limit how many trailers per movie
* Option to order trailers by size
* Option to prefer official trailers
* Option for local trailers only
* Option for supporting [prefer local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#prefer-local-trailers) capability to allow You Tube trailers for Mezzmo web interface
* Option to [automatically adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) / standardize trailer frame rates
* Option to [adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) trailer audio level  
* Option to set output trailer output format to mp4 or mkv and perform [bulk adjustments](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-formats) to current local trailers - **New**
* Hardware encoding acceleration to improve speed
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Show and delete orphaned local trailer files with do not have a Mezzmo database trailer entry
* Full detailed logfile
* Full Trailer checker statistics
* [CSV Export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) of trailer information, checker history and movies in the Mezzmo DB without trailers.
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>


