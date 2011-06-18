
# Version 0.5.0 #
6/5/2011

## General ##

This version sports a major overhaul to the back-end. It is not 100% complete, but I won't be able to work on it for a few days and I wanted to get it released now rather than delay it for the sake of the couple of things that aren't updated.

I'll spare you the boring details since they were mostly for my benefit, but one big change you can expect to see is that there's no more delay in modifying the page layout. Previously, BetterCupid would wait until the page was finished loading before working its magic, so you would briefly see the standard page, and then things would change. Now, BetterCupid modifies the page as its being built by the browser so that it almost appears as if it was already designed that way. Personally, I think the effect is really slick and well worth the extra effort.

Continue on for a list of the other things to expect in this new version...

## Move Right With You ##

+ Panels are now less jumpy when moved and they better respect their boundaries. There shouldn't be any more issues where it doesn't move all the way up or moves down too far and lengthens the screen.
+ More right-hand panels have been added to the list of moveable panels.

## Photobrowser ##

+ Thumbnails are bigger and even more visible than before.
+ The "Improve matches" and "See more matches" links have been moved up under the thumbnails so that the whole thing takes up that much less space.

## Bug Fixes ##

+ The photobrowser only affects the home screen now. It was breaking the one on Quick Match. I'll have to handle that one differently.
+ The thumbnails on the match search page will no longer get really big and run together when addons are changed. This was happening due to a bug in Chrome (66806). Until it's fixed, I'll have to do all my styling through javascript instead of css.
+ The page numbers are back at the bottom of the Match Search page as well as at the top. I never intended to remove them from the bottom, but I accidentally did when I got rid of the options from v0.1.0.