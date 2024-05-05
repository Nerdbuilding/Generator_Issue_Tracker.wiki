# Pre-Alpha0.1.0
_May 05, 2024

_

This was another under-the-hood update. Our front end code has been entirely converted to TypeScript for more robust error catching while developing, and we've also switched to using Redux Toolkit for state management. This along with some changes to our build process has been part of ongoing effort to improve website performance with smaller file sizes and excluding development code from the production build.

Oh, and the logo is a more reasonable size on the homepage. Look, it has text down there!


# Pre-Alpha0.0.10
_July 23, 2023_

This update is mostly under-the-hood code cleanup, but we've also thrown a couple tiny new things and some bug fixes in here.

## New Features

* *Email List:* You might have noticed the email list signup block on the homepage. This is a separate signup from your Nerdbuilding account so you can specifically opt in to non-system emails. We have no reason to send you a bunch of crap every day, so no worries about spam. We'll mostly sed out big announcements, like app updates, crowd-funding opportunities, or even sometimes free stuff!

## Tweaks and Improvements

* *Code Improvements:* The effort to clean up and update the code continues. You might not notice anything, but better code is easier to work with and less prone to bugs. It's like... serving food out of a dirty kitchen versus a clean one. Yeah, probably the best analogy we could think of. _shudders_

## UI Changes

* *Homepage Logo:* We made the logo a more reasonable size. Now you can tell there are other things on the page!

## Data Changes

* *New Fantasy Races and Sources:* We've added 2 new sources and the races to go with them: Dragon Age and The Legend of Zelda. Now, if your RPG is set in Thedas or Hyrule, you shouldn't need to do as much converting.

## Bugfixes

* Fixed fish being repeated in the list of an animal's food sources.
* Fixed a bug with fauna generation where predator animals wouldn't take certain prey into account. Polarbears will no longer subsist only off of clams, clams, and oisters when there are perfectly good penguins woddling around.
* Fixed a problem with the link generated in some of our system emails, which prevented some users from verifying their email address for shorter cooldowns and whatnot


# Pre-Alpha0.0.9
_June 6th, 2022_

## New Features

* **Water Tables:** This one's been in the works for a while and is still in an early stage, but settlements will now display the depth of the water table and whether it will typically rise or fall during a given season. Some seasons may also indicate that flooding is possible, should the water table rise enough. You might also occasionally generate a settlement which has an aquifer.
* **Population Ranges:** For those of you who want a little more fine-grained control over the range of population in your settlements, there is now a new feature in the "More Options" dialog for just that. You can narrow the range within a selected settlement type, or you can simply set a range and the generator will only generate settlements which support a population within that range.
* **Sources for Races:** Also in the More Options modal, there is now a new selection for the RPG source from which you'd like your primary race to be chosen. These are basic for now, but we will be expanding into more game systems and fantasy settings as time goes on.

## Tweaks and Improvements

* Your browser should now remember your choice for the measurement system you prefer to use (if you aren't in incognito mode). US users should no longer need to select "Customary" every time you load up the site.
* Major under-the-hood code refactors that will be ongoing. These are meant to make expanding functionality easier, cleaner, and less prone to bugs/regressions.

## Data Changes

* More races to fit with the added game systems.

## Bugfixes

* A bunch of bug fixes related to the refactor. Please report any weirdness we failed to catch!


# Pre-Alpha0.0.8
_March 20, 2022_

## New Features

* **Dropdown Tooltips:** Perhaps one of our most requested features has been to give some description of the various features of a settlement's environment. This is a massive project, but we're happy to present to you tooltips which will display when you hover over an option in one of the dropdown boxes for choosing things before generation. You can still Google "dissected Breaklands" if you want, but if a brief description will suffice, we've finally got you covered!
Note: Basic tooltips don't work on mobile, so we'll keep working on a solution for mobile users
* **Choose What to Export:** Now, when you choose to export a settlement to World Anvil or download/copy settlement markup, you can optionally exclude certain sections of information if it isn't relevant to your specific needs. Just click the "Include Sections" button and uncheck the sections you don't want.

## Tweaks and Improvements

* **Population Age Ranges:** On the demographics tab, the column headings of the population table will now display the age range of each group.

## UI Changes

* **Hamburger Menu:** Apparently, white on white is pretty difficult to see - go figure! We've changed the icon color to make it stand out a bit more when the button is white.

## Data Changes

* **More Races:** For variety, we've added more race names to the list. As usual, we have no idea what kinds of people live in your world, but you're a little more likely to find your primary in the list. Our next update will allow for some filtering based on game system, so you'll be able to filter the list somewhat.

## Bugfixes

* Stone generation should now properly obey the restrictions on temperature zones.
* Plenty of typo fixes


# Pre-Alpha0.0.7.2
_February 21, 2022_

## Tweaks and Improvements

* Changed heading levels in exported markup to be one level lower - section headings should start at level 2 instead of 1

## Bug Fixes

* Newly created World Anvil articles should no longer be marked as NSFW - We don't give you that kind of data (yet)
* Measurements should now change from metric to customary in exported BBCode, HTML, Textile, and Markdown depending on your current setting
* The list of properties on Water Features should now behave properly when there are 2 features
* Bulleted lists in Textile and Markdown have been fixed


# Pre-Alpha0.0.7.1
_February 10, 2022_

## New Features

*NOTICE:* Due to the recent changes in EU laws, we've switched off our Google Analytics tracking to be more GDPR compliant. We're looking into other, less invasive analytics solutions, but for now, we no longer have any idea what you're doing on our site, so behave!

* *New Export Options:* In addition to the new BBCode export option, we've also added export options for HTML, Textile, and Markdown. Users of Obsidian Portal, Legend Keeper, and GM Binder should now find it easier to get some information about their settlement in an easily copy/paste format.

# Pre-Alpha0.0.7
_January 31, 2022_

## New Features

* __WorldAnvil Integration:__ It's finally here! WorldAnvil guild members can now link their WA account to their Nerdbuilding account by generating an API Key. This will allow you to export settlements generated on Nerdbuilding to a new article on WorldAnvil, making it much easier to transfer information.
* __Export as BBCode:__ To support easier information transfer for non-paid WorldAnvil users, we've added a new download/copy format for settlement information. You can now choose to save or copy the settlement in BBCode format from the Export panel.
* __WorldAnvil Link:__ There is now a link to our WorldAnvil page in the site footer

## Tweaks and Improvements

* __New Icon Sizes/Formats:__ In a continued effort to better support mobile users, we've added new sizes and formats for icons and a manifest file which should improve your ability to shortcut our app on your phone.
* __Performance Improvements:__ Some code changes should hopefully improve initial load times for the site
* __Code Cleanup:__ Just a whole bunch of changes/cleanup under the hood to facilitate easier development in future

## UI Changes

* __Dropdown Sorting:__ Various dropdown menus for choosing settings before generation have been sorted in a more logical way
* __Population Ranges for Settlement Type:__ It was brought to our attention that - when translating the site from English to other languages - several options in the "Type" dropdown become the same word, creating some confusion. To improve clarity, we've added the possible population range of each settlement size to the dropdown.

## Bugfixes

* Fixed the feedback form not submitting. We were wondering how we went months without any bug reports. Turns out the bug reporting feature was broken.
* Fixed the water feature information on the Geography panel still saying "Fish" instead of "Aquatic Animals"


# Pre-Alpha0.0.6
_November 27, 2021_

## Important Note

As we were working on this release, a major bug was discovered for settlements of version 4. Landforms and landscapes were not being stored on the settlement data, which has made them impossible to import/load back into the generator. This bug has been fixed and the update script will attempt to fix these settlements while updating their version. However, this might result in different geography and some things might not be entirely consistant. Apologies for this, but that's unfortunately the danger of early development. We hope this doesn't cause too many problems.

## New Features

* Settlements on a great lake will now show you the distance from the coast of that lake, along with its distance from the nearest marine (sea/ocean) coast
* Recent Events: Calamity - Settlements with abnormally low populations will now generate with a recent calamity. This is the first of our generated events; we've put it in early as a quick fix because we've been getting a lot of remarks and "bug" reports when a settlement has more residences than people. This is not impossible, so now you'll have a hint as to why it might have happened.

## Tweaks and Improvements

* "Distance from the Coast" has been updated to "Distance from the Marine Coast" to clarify that this refers to the settlement's distance from the nearest sea/ocean, whether or not that coast is close enough to directly matter to the settlement. This will also differentiate it from the new "Distance from the Great Lake" measurement.
* Some dropdowns have been re-ordered:
	* Settlements are now ordered by size
	* Temperature Zones are ordered by temperature range
	* Biomes are ordered by rainfall
	* Water features have been ordered and grouped a bit more sensibly
* Greatly Reduced the chance of a settlement generating with a "sparse" population density
* Added World Anvil to the icons in the footer
* Major code cleanup and improvements

## UI Changes

* The footer should now appear at the bottom of the screen on desktop when no settlement has been generated
* A styling error on Firefox that causes generated data to overflow its container has been "fixed". The area is now scrollable, which isn't what we wanted, but it won't behave otherwise.
* Changed "Download Raw Settlement JSON" to read "Download Importable Settlment Data" to hopefully clarify further which data can and cannot be later imported.

## Data Changes

* Mangrove swamps are now marked as a coastal marine landscape to ensure they always generate on a sea or ocean
* The first of our generated events have been added: Calamities for settlements with very low population density
* River widths have been adjusted to better align with their apparent size

## Bugfixes

* Improved the code for generating landscapes and landforms after a quick and dirty hotfix in 0.0.5.1
* Fixed biomes not caring whether the chosen landform should forbid them
* Getting the same error twice in a row when submitting a form should no longer make it impossible to try again
* Fixed a major bug where landscape and landform IDs would not be saved on a settlement, making them impossible to import or load

# Pre-Alpha0.0.5.1 - Hotfix

## Bug Fixes

* Corrected an oversight in landscape filtering that would allow impossible landscapes to be selected during generation even though they were filtered out in the dropdowns - causing generation to fail. (#71)


# Pre-Alpha0.0.5
_October 31, 2021_

## IMPORTANT NOTICE
Due to the greatly revamped generation of animals, loading up or importing old settlements will result in a complete regeneration of livestock, fish/aquatic animals, wild animals, flora, and professions. Unfortunately, there isn't a reliable way to make the existing data backward compatible.

## New Features

* Flora and Fauna Tab: All the most prominant plants and animals in the settlement's region will now be detailed in a new Flora and Fauna tab, separated into categories with some (hopefully) useful information
* Animal Food Sources: Animals gotta' eat, and in our continued effort to make sure generations follow some standards of reality, animals will now require that fitting sources of food are available in order to generate.
* Choose Water Features: You now have the option of selecting which water features you would like to generate in your settlement. The "Primary Water Feature" is tied to the greater landform, and the "Secondary Water Feature" is tied to the landscape and/or what is necessary to support settlements of certain sizes.
* Settlements on certain landscapes will now generate on the leeward or windward side

## Tweaks and Improvements

* More than 2 wild animals will now generate, ensuring a mix of prey and predator species to support the new food sources system
* Trees, fish, livestock, and wild animals have been removed from the "Resources" tab, as they are now displayed in greater details on the "Flaura and Fauna" tab.
* Each water feature will now generate a number of fish depending on it's size. (Oceans will have a larger variety of fish than lakes or narrow rivers etc).
* The message length for feedback has been reduced to 50, down from 100 characters. We want detailed feedback, but if you're just reporting a typo, 100 characters might be hard to fit without padding in some nonsense.
* The feedback form button will now become available once the RECAPTCHA is passed, but will display an error message if the other requirements of the form are not met when it is clicked. This will hopefully make requirements clearer.
* Backend code improvements
* System emails will now come from "noreply@nerdbuilding.com" instead of a much longer, less professional-looking address.

## UI Changes

* The site has received a bit of a UI overhaul in an effort to make it more mobile friendly.
	* Layout changes on the landing page
	* The sidebar on the generator page is now gone. Instead, there is a menu button in the top right corner of the screen that will display the options previously in that panel, as well as account related buttons which were previously on the top bar. this menu will be available site-wide and should redirect you to the generator page if you choose to upload/import a settlement while viewing a different page
* The "Resources" block on the "Overview" tab has been tweaked slightly. Wild animals have now been split from livestock and "Fish" has been changed to "Aquatic Animals", allowing for a wider array of options: Whales aren't fish.

## Data Changes

* Greatly expanded the number of wild and aquatic animals available for generation.
* Expanded the products and uses of plants and animals.
* Added the "Fungus" type of flora.
* Increased accuracy of some flora/fauna generation requirements.

## Bugfixes

* Minor typo and grammar fixes


# Pre-Alpha0.0.4.2
_October 16, 2021_

## Bug Fixes

* Attempting to upload the wrong version of settlement data (the reader-friendly instead of the raw) should now display a descriptive error instead of locking up the modal. (#62)


# Pre-Alpha0.0.4.1
_October 2, 2021_

## Bug Fixes

* Fixed a generation error that could occur when preselecting a biome (#58)
* If an error occurs while filtering dropdown options, the site will now fallback to the previous options you had selected which resulted in successful filtering. This should hopefully prevent problems caused by delays that might allow a user to unknowingly select options that should not be allowed. (#59)


# Pre-Alpha0.0.4
_September 19, 2021_

## New Features

* There is now a new "Districts" tab that will appear when a settlement has districts.
* Districts now have a population, their own building styles, and descriptors of their aesthetic, cleanliness, and upkeep.
* Settlements without districts or settlements where some urban population lives outside of any established district will also have a "non-district" building style, aesthetic, cleanliness, and upkeep. This is combined with the the information of the districts to generate averages for the entire settlement.
* The population of a settlement is now divided between "urban" and "rural" to describe how many people live in the settlement proper and how many live in the surrounding lands.

## Tweaks and Improvements

* The number of settlements a registered user can save to their account is up from 5 to 15.
* Registered and verified users will now only have wait 2 seconds to regenerate, down from 5.
* Wild animals now take into account the geography of the settlement.
* When you load in a previously saved settlement from your account or browser with an outdated version, the updated version should now be re-saved to prevent certain information from changing each time you load it.

## Data Changes

* Refined some landscape/landform relationships.
* Increased index of Wild Animals to offer more variety.
* Increased index of Livestock to offer wider range of mundane livestock.

## Bugfixes

* Livestock counts will no longer display decimals. You should no longer have 834.25344589782 ducks
* Fixed an issue with authentication information loading incorrectly until a page refresh

# Pre-Alpha0.0.3
_August 15, 2021_

## New Features

* Settlements within around 100 miles of the coast will now generate whether that coast has warm or cold ocean currents (#27)
* Settlements now indicate the direction of their prevailing winds (primary air currents). This and the feature above are two more small steps toward the complex climate simulation we'd like to eventually offer. (#28)
* Under the "Demographics" tab, the "Profession Breakdown" section has been made into a tab widget. This will help immensely in the future when we have 15+ categories with many more professions underneath. (#38)
* More wild animals have been added, filling out some of the more extreme climates

## Tweaks and Improvements

* Changed the label of "Crops" in the Resources block on the Overview to "Cultivated Crops" to clarify that these are the plants being farmed by the settlement, not necessary everything that is available in the area. (#25)
* The names of livestock now indicate their broader species (such as cattle or chicken), so you don't have to Google obscure subspecies to figure out if your settlers are raising cows. (#35)
* Added minimum depth requirements to certain marine life. No more whales in your crater lakes. (#30)
* For clarity, the subtropical and tropical seasons of "Dry" and "Wet" have been renamed to "Dry Season" and "Wet Season", which make more sense as block headers. (#32)

## Bugfixes

* Fixed a typo where 'loamy' soil was displayed as 'laomy' (#37)
* Fixed a mixup of biomes for polar and subpolar regions. (#33)

# Pre-Alpha0.0.2.1 - Hotfix

* Fixed assigning professions to more middled age and early senior members of a settlement than actually existed: Put the farmer zombies back in the ground. (#24)

# Pre-Alpha 0.0.2 Updates

## New Features

* Settlements now have a distance from the coast (the nearest large body of water with currents) (#17)
* Settlements can now generate below sea level in the case of coastal lowlands (#21)
* Fresh and brackish bodies of water now contribute to ground coverage, meaning cover flora can now generate in deserts with suitable water sources (#8)
* Users can now choose population density in the Addition Options filter dialog. (#13)
* Feedback Form: Registered users will now have a new button on the Generator page allowing them to send feedback, bug reports, or general messages from the site itself. This probably isn't the most effective way to communicate with us, but we will receive and address messages sent via this form. (#5)
* When loading a settlement generated in a previous version, it should now be updated to be compatible with the current version of the app. Backward compatibility will be maintained within reason but may not always be guaranteed over very long stretches of time (#16)

## Data Changes

* Started some general database cleanup, improving consistency and hopefully allowing for more efficient code in future
* Increased index of Wild Animals to offer more variety
* Increased index of Livestock to offer wider range of mundane livestock

## Tweaks and improvements

* The number of residential buildings are now dependent on the population density as opposed to the other way around. (#14)
* 'Salt' bodies of water will now be described as 'salty' instead. (#10)
* Uncommon salinity levels for bodies of water should now be displayed on the overview panel. It is noteworthy that a river is brackish or a sea is briny (too salty to support life), so the information should be presented in a more obvious place. (#7)
* In response to some feedback, we've added a bit of styling to the information blocks, making them more distinct from one another. (#15)
* Reduced the chance of a body of water generating as briny (too salty to support life) (#23)
* Removed the concept of a "latitude zone" seperate from a "temperature zone". Elevation will still adjust temperature, but the climate zone will not change. (#22)

## Bugfixes

* A generation error that resulted from users being able to select biomes that should not be possible with Eolian landscapes has been addressed: These biomes are now forbidden by the landform itself, not just the landscapes. (#18)
* A generation error that could occur when a large settlement is selected and generates in a landscape that would not allow for a large fresh water source has been addressed. (#19)
* Some landscapes are meant to only exist in certain climates. This should now be taken into consideration properly. (#6)
* Fixed distances of several miles in customary displaying as feet. (#20)