Theres a 2nd desktop on this machine that I can VNC into and that you can control.  In that desktop you have access to a Firefox profile with gabe@busuttil.ca's email and Google Account.  I just shared a bunch of pictures I took of my dad's paintings (using Google Photos) that we're going to use to improve/update this website.  Download all the pictures, crop each 1 so it's just the artwork, not the frame or background.  I tried to 3D align the camera lense with the painting but where it's not perfect, transform the image such that the artwork is a near-perfect rectangle.  Do this for existing IMG_*.jpg pieces that never got   Take the best capture of each piece of artwork and put it in the www folder, remove any IMG_*.jpg duplicates and update the list of paintings in index.html.

Along with all the photos I took & shared, I also took 2 videos.  Those videos have my mom describing the approximate year that each painting was drawn.  Populate an index.csv file from those videos with columns for:
  - filename
  - captured
  - medium (art-world lingo: ie. "acrylic on canvas", "ink on paper", "watercolor on paper", etc)
  - description
  - created
  - notes
Transcribe anything that's said about a painting in notes, try and get the created date as close as you can to correct with the format 2026-12-24.  Use your best guess at each date and put 00 for months and/or years you're unsure of.  Always take a stab at the year.  Also, modify/enhance the metadata of each picture such that it retains everything already there and gets the extra bits of information collected in the csv.

Update:
I changed title to description in csv.  Do so in metadata as well.  Those are good descriptions, leave them.
use proper art-world phrasing for medium (see examples)
under each piece, instead of the description it should say ie. "pencil on paper {emdash} 2022".  And when we're not sure of the year add "c. " in front of the year.  Being not sure of year should be recorded in csv, ideally in created field - same goes for metadata.
when visiting the site, first download the image of the painting you're looking at, then proceed to download all images so that when you get to that piece you don't have to wait for it to load.

The titlebar for each artwork's page should be "Tony Busuttil c. 2020 — acrylic on canvas" (or whatever medium).  The index shout just be "Tony Busuttil"
the pieces should be ordered reverse-chronologically
deemphasize the subtitle on each page - even less contrast than "INDEX"
When I open the csv in excel on windows the csv notes quotes look all weird, fix that
tony.busuttil.ca#index should be the index page's address

bio with photo underneath the site title on the index page (without disrupting the current layout):
Anthony Busuttil was born in Hamrun, Malta in 1951. After growing up in the Mediterranean, he immigrated to Canada where he married his muse, Cathie. He enjoys being outdoors, especially swimming in warm waters, playing with his grandchildren, and staying active. Tony's paintings have been featured in Windsor art galleries as well as in many relatives' homes and local businesses. Thank you for visiting his site. Please contact art@busuttil.ca with any inquiries.

I notice when viewing from a phone that when I click the right side of index that instead of going to the index it will often navigate to the next picture.  Im guessing fixing the z-index of index will fix it but you know better than me.  Not sure if this is also an issue with the left side as well but if it is plz fix there too.
Also, give me a short and simple Docker or python 1-liner to serve this site on my local network and put it in README.md without relying on any extra file

Patch the issues we found:
- Silently aborted image loads stay blank forever
- Pinch-zoom / vertical drags can accidentally navigate on mobile

can we prioritize the page you're on during in-flight preload.  Definitely want the page you're on to preload first, followed by the neighbors and thumbnails then in order of proximity to your current page.  And if navigation is changed, stop what you're doing and download + paint this page before continuing with the preload

1 more thing I noticed the <,> navigators almost always hover overtop of the pieces on mobile.  When the image takes up the full width of the page, can we show the navigators below the image instead of overtop?  I like how the whole right/left column can be used to navigate though, just dont want the art to ever be obstructed
