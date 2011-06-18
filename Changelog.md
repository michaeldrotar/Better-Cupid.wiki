# Changelog

# Version 0.5.0
6/5/2011

## General

This version sports a major overhaul to the back-end. It is not 100% complete, but I won't be able to work on it for a few days and I wanted to get it released now rather than delay it for the sake of the couple of things that aren't updated.

I'll spare you the boring details since they were mostly for my benefit, but one big change you can expect to see is that there's no more delay in modifying the page layout. Previously, BetterCupid would wait until the page was finished loading before working its magic, so you would briefly see the standard page, and then things would change. Now, BetterCupid modifies the page as its being built by the browser so that it almost appears as if it was already designed that way. Personally, I think the effect is really slick and well worth the extra effort.

Continue on for a list of the other things to expect in this new version...

## Move Right With You

+ Panels are now less jumpy when moved and they better respect their boundaries. There shouldn't be any more issues where it doesn't move all the way up or moves down too far and lengthens the screen.
+ More right-hand panels have been added to the list of moveable panels.

## Photobrowser

+ Thumbnails are bigger and even more visible than before.
+ The "Improve matches" and "See more matches" links have been moved up under the thumbnails so that the whole thing takes up that much less space.

## Bug Fixes

+ The photobrowser only affects the home screen now. It was breaking the one on Quick Match. I'll have to handle that one differently.
+ The thumbnails on the match search page will no longer get really big and run together when addons are changed. This was happening due to a bug in Chrome (66806). Until it's fixed, I'll have to do all my styling through javascript instead of css.
+ The page numbers are back at the bottom of the Match Search page as well as at the top. I never intended to remove them from the bottom, but I accidentally did when I got rid of the options from v0.1.0.

# Version 0.4.0
6/1/2011

## Bug Fixes

+ A search filter will not start running until all the pages have been loaded. This way, everything gets filtered instead of just what's available at the time.
+ On the questions page, the loading message will now visibly count all the way up to the last page. Before, it would show like 17/18 and then freeze as it sorted all the questions.

## Questions

+ During the initial load, once it's loaded all the pages, it will now show a message stating that it's sorting all the questions. If there are more than 500 questions to sort, it will also display a message to let you know that it may take awhile and that Chrome may say the page has become unresponsive. Unfortunately, I don't have a better way of searching this much data without freezing the page, but I'll have to work on it.
+ A progress bar has been added that'll appear beneath the search box while a search is running. It will disappear when the search has finished.
+ When a search is started, any pre-existing results will be faded out to show that they may not be a real result. For instance, take the instance of having 1500 questions to search through. You run search A and questions 1000 and 1200 are visible at the end of it. You then run search B and questions 1000 and 1200 are still on the page because the search algorithm hasn't checked them yet. In order to indicate that they haven't been checked yet, they'll now be faded out and then they'll either be removed or faded back in once the search algorithm reaches them.