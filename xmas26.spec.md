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
