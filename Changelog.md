### v3.2.2 - 11/3/26
- Make cover art during the game load look like how it does in the library
- Update cores
- Update packages

### v3.2.1 - 10/24/26
- Update themes to be more consistent with the Indigo one so they look prettier

Old: 
<img alt="Screenshot_20261024_211322" src="https://github.com/user-attachments/assets/2cf9b909-beec-4008-b765-1795c1e28825" />

New:
<img alt="Screenshot_20261024_211332" src="https://github.com/user-attachments/assets/4d4e5706-c2f8-418b-ad34-0c736c5625c9" />

- Fix issues with PSP lag when playing from a loaded state
- Fix multiple game instances being able to run (which would lower performance by having one in the background)
- Move save states and cover arts to OPFS
- Make save states delete when you delete a game



## v3.2.0 - 9/27/26
- Add RetroAchievements support
- You can enable it and log in through the settings page. 
<img alt="Screenshot_20260927_194517" src="https://github.com/user-attachments/assets/f4edd571-a135-43df-92b0-d6503b543bef" />

- Login Modal
<img alt="Screenshot_20260927_194616" src="https://github.com/user-attachments/assets/0bfc90e1-606a-48a6-9966-e9aea3c63d5d" />

- The achievement toast will appear when you start the game or get an achievement
<img alt="Screenshot_20260927_194831" src="https://github.com/user-attachments/assets/7973a331-757e-4621-bc8c-443d86f1f3df" />

- View your achievements for a game through the Game Settings menu or by right-clicking a game in your library
<img alt="Screenshot_20260927_194919" src="https://github.com/user-attachments/assets/515bd4dc-0b4f-4b95-b3df-ba69f937a552" />
<img alt="Screenshot_20260927_195333" src="https://github.com/user-attachments/assets/c4909e45-c74f-4f98-b556-f28d8efc2bb4" />

- Achievements modal looks like this: 
<img alt="Screenshot_20260927_195551" src="https://github.com/user-attachments/assets/fae05bfc-b319-4759-8e6a-9bf30561eda1" />

- Clicking on the Game Page button seen in the image above will take you to the game's RetroAchievements page to see more details about it. 


### v3.1.6 - 9/1/26
- Fix analog keyboard mapping issues
- Update melonDS DS core to v1.3.1
 
### v3.1.5 - 7/25/26
- Adjust button positions for modals

### v3.1.4 - 7/6/26
- Add "add game" button under no games text
- Update packages 

### v3.1.3 - 6/23/26
- Change uploading overlay on game cards
- Change system picker and state manager texts
- Add automatic system detection based on file type

### v3.1.2 - 6/9/26
- Add multi-disc support ([Guide](https://github.com/joethun/joetemulator/wiki/Multi%E2%80%90Disc-Game-Guide))
- Add melonDS DS (newer melonDS core), comes with microphone support and improved performance
- Clean up files and update packages
 
### v3.1.1 - 6/4/26
- Add warnings for tab closing when you are in a game or uploading one
- Add "other" section in the controls menu for things such as the DS microphone or insert coin

## v3.1.0 - 5/31/26
Custom RetroArch frontend, save state manager redesign, and many bug fixes and general improvements
- Custom frontend instead of EmulatorJS
  - Still uses EmulatorJS cores
  - Better integration with the site's UI
  - Better analog and multiplayer controller support than EmulatorJS
  - Save state on game exit
  - You now open the save state manager in game
<img alt="image" src="https://github.com/user-attachments/assets/82a68173-75f3-4171-a8d4-2ac37ecac5f0" />

- Save state manager redesign
  - Shows a screenshot of game at that point
  - States export as zips with the game state file and the screenshot
  - Only says the time instead of the full date on each box
<img alt="image" src="https://github.com/user-attachments/assets/ed114030-cf4b-4f8e-81db-935717a3050b" />

- General improvements
  - PSP is now playable now due to hardware rendering
  - Intellivision support

### v3.0.3 - 4/9/26
- Make save states delete with the game

### v3.0.2 - 4/7/26
- Fixed themes page rerendering every time you clicked its sidebar button
- Updated themes menu so it better matches the rest of the site. **Colors look washed out in the images below**
- Put themes in rainbow order

New:

<img alt="image" src="https://github.com/user-attachments/assets/94c96ea3-dbe5-4c6d-8c85-81b95a49912a" />
 
Old:

![Screenshot_20260407_184013](https://github.com/user-attachments/assets/845423bd-58d3-4b8d-9ac3-cea5a1b44962)

### v3.0.1 - 4/6/26
- Backported PSX button mappings from nightly
- Updated auto-save state intervals

# v3.0.0 - 4/5/26
- Library management system instead of having to upload a game every time you reload the page
- No longer has useless home and help pages
- Auto-cover arts
- Auto-save states
- Import and export save states
- Much better UI
- No longer supports Webretro or Ruffle
- Changed from Infinity Free hosting to Netlify

New:
<img alt="image" src="https://github.com/user-attachments/assets/be11ca00-2da3-4945-95d2-329eb5bf79af" />

Old:
![old](https://github.com/user-attachments/assets/d10afa0b-6b0d-43f6-ae43-c3d63e52ed5b)



***



### v2.7.3 - 9/21/25
- Updated the EmulatorJS page's CSS
- Changed a p tag thing to span

### v2.7.2 - 9/13/25
- Changed some of the auto loading stuff for EmulatorJS

### v2.7.1 - 9/8/25
- Added the same fade animation that's on buttons to underlined text

## v2.7.0 - 9/6/25
- **REWRITE** of:
  - Index/home page
  - Help page
  - EmulatorJS Javascript and CSS files
  - Webretro page's (Retroarch) Javascript
- Theme system was removed, will be re-added.
- Retroarch page is now known as "Webretro" (EmulatorJS is Retroarch too so it didn't really make sense)
- New animations for index and help pages
- Fixed transparency effect not working on the Webretro page

### v2.6.5 - 9/3/25
- Changed #f9f9f9 things to pure white
- Changed the head of all the pages' HTML to be similar
- Changed default save state method to be download. This behavior can be changed in the settings. (You can still save/load from the browser with F1 and F2.) 

### v2.6.4 - 8/30/25
- Removed text that popped up when you had no save state and tried to load it specifically with F2
- Removed "help" h1 at the top of the help page
- Removed top padding from index page

### v2.6.3 - 8/24/25
- Removed saves (not save states) because they don't work 99% of the time
- Fixed "Atari" section not having a colon
- Added text to the help page

### v2.6.2 - 7/25/25
- Fixed custom themes not working.
  - Fixed default themes not working after this change.

### v2.6.1 - 7/18/25
- Changed browser save state buttons to F1 and F2 (On Chromebook, pressing the Search/Launcher key turns the top row into 'F' keys).
- Optimized JavaScript files.

## v2.6.0 - 7/15/25
**ADDED FLASH PLAYER!!!**
It's not included on the top menu bar, as the site's mainly for retro systems, but it **can be found on the help page** as "Flash Player"

- Optimized files 
- Made internal improvements to the theme system **(You might need to hard refresh every page and choose your theme again)**
- Changed the EmulatorJS settings menu

### v2.5.3 - 7/13/25
- Many systems now automatically load based on their file extension (So you won't have to choose the system) 

### v2.5.2 - 7/7/25
- Changed "joe t web emulator" to "joe  t emulator" so it's more consistent with the URL and other things.
- Changed/removed buttons on the Retroarch page.
- Fixed updates not applying on the Retroarch page.
- Removed cloud upload buttons on the Retroarch page, as all 3 didn't work.

### v2.5.1 - 7/6/25
- Re-added PSP

## v2.5.0 - 7/5/25
- EmulatorJS v4.2.3 (minor release). [Patch notes](https://github.com/EmulatorJS/EmulatorJS/releases/tag/v4.2.3)
- Added DOSBox core, so you can now play DOS games.
Screenshot of Doom 2 running: 
![Doom 2 using DOSBox core](https://github.com/user-attachments/assets/590101b2-c323-4d62-a76f-0553ef3d73e1)
- Changed text on the help page again.

### v2.4.1 - 7/4/25
- Changed some theming on the Retroarch page
- Fixed custom themes not working on Retroarch page
- Changed order of some of the systems at the bottom of the EmulatorJS system chooser
- Changed "Panel" text on the custom theme menu to "Panel/Button"

## v2.4.0 - 7/3/25
- I said I added 14 systems a while ago, but 12 of them didn't work. Now they do!!! (at least they should)
- You can now **quick save state** to the browser (meaning no downloading files) on the EmulatorJS page by pressing - for save and = for load **(CHANGED TO F1 AND F2 AS OF v2.6.1)**
![Screenshot_20250703_031313](https://github.com/user-attachments/assets/9e4863aa-42fa-427e-99de-4522c74ca38c)

- Changed text on the help page for 27th time and organized JS and CSS files into folders

### v2.3.2 - 7/2/25
- Fixed DS touch not working on the Retroarch page
- Fixed Retroarch page's keybind and save menu themes being broken

### v2.3.1 - 7/1/25
- Removed buttons on the EmulatorJS page when you're in game, changed icons for others
- Fixed Retroarch box being down and to the right of the center of the page

## v2.3.0 - 6/14/25
- EmulatorJS v4.2.2 (major release). [Patch notes](https://github.com/EmulatorJS/EmulatorJS/releases/tag/v4.2.2)
- Made it so your save states stay in the browser instead of you downloading them for the EmulatorJS page

### v2.2.5 - 6/5/25
- The box on the Retroarch page has the same dimensions as the one the EmulatorJS page.
- Gave Retroarch page the same animations as the EmulatorJS one. 
- Made it so the Retroarch page has a black background after the game loads and fixed errors.
- The help page now has a link to the old Retroarch emulator in case you want to use that

### v2.2.4 - 6/3/25
- Fixed Retroarch page being completely broken for a week without me fixing it. 🛜

### v2.2.3 - 5/30/25
- Fixed bold text being different widths between pages

### v2.2.2 - 5/27/25
- Changed some text on the help page and fixed custom theme bugs

### v2.2.1 - 5/14/25
- Made some UI improvements to the Custom theme menu
![new](https://github.com/user-attachments/assets/18499f7c-745c-4faa-a0d8-47423fb20319)


## v2.2.0 - 5/13/25
- CUSTOM THEMES! YOU CAN CHOOSE ANY COLOR OF THE IMAGINATION TO USE FOR THEMES!!!!!! Also I fixed the bright yellow theme being inconsistent on different pages
![example](https://github.com/user-attachments/assets/d10afa0b-6b0d-43f6-ae43-c3d63e52ed5b)
Custom theme menu: 
![image](https://github.com/user-attachments/assets/a3e25f41-45c3-4c90-aaeb-623337c5bd61)

- The EmulatorJS loading screen is now the same as the background color from the theme

### v2.1.4 - 5/12/25
- Added some cool animations to the emulatorjs page, the emulatorjs ui matches with the chosen theme in game

### v2.1.3 - 5/11/25
- Changed some UI in the emulatorjs page, everything uses local files now

### v2.1.2 - 4/30/25
- Completly got rid of the old Google site from the help page because it was really bad. 🦐

### v2.1.1 - 4/24/25
- I removed the Retroarch animations in the last update, now I added better ones

## v2.1.0- 4/18/25
- Changed the EmulatorJS page to look similar to the Retroarch one (also removed latest and nightly because they're unneeded)

### v2.0.5 - 4/17/25
- Fixed help page default theming and changed text on it

### v2.0.4 - 4/15/25
- (retroarch) Updated some theming

### v2.0.3 - 4/14/25
- (retroarch) Changed some theming, rearranged some buttons
- (retroarch) Centered the game canvas (the screen) because it was slightly to the right for whatever reason

### v2.0.2 - 4/12/25
- (retroarch) Significantly reduced file size from 43 KB to just 10 KB. This due to the fact that I used jsDelivr instead of putting everything in 1 HTML file, which means the page won't take 76 years to load
- (EJS) Also reduced file size
- (retroarch) Removed the ugly ?core=autodetect in the URL
- (retroarch) Made the top bar transparent so it doesn't conflict with other elements

### v2.0.1 - 4/11/25
- (retroarch) Changed font sizes
- (retroarch) Made it so colors are more consistent, made the center box bigger

# v2.0.0 - 4/9/25
- **ADDED WEBRETRO EMULATOR!! (to replace the old retroarch page)** There are lots of bugs, so I'll add patches soon.

### v1.3.1 - 4/5/25
- Removed PSP from the console list as it was either slow when it worked or completely broken. I will readd it once it either updates to fix it or I figure out how to get it to work
- Fixed new theme issues and removed unnecessary code. 😼

## v1.3.0 - 4/4/25
- THERE ARE NOW 14 THEMES TO CHOOSE FROM!!!! Added colors in between each other, meaning double the colors: +2 more, black/white and beige. 🐴

### v1.2.3 - 4/3/25
- Changed text on the "help" page
- Centered a question mark on a button and removed unnecessary code

### v1.2.2 - 4/2/25
- Removed all the versions from the dropdown other than latest, stable, and nightly

### v1.2.1 - 4/1/25
- Fixed CSS bugs and changed the EmulatorJS page to use the same CSS as the rest of the site. 🐸

## v1.2.0 - 3/31/25
- 14 new systems added:
  - Arcade (FinalBurn Neo)
  - Panasonic 3DO
  - ColecoVision
  - NEC TurboGrafx 16
  - SNK NeoGeo Pocket
  - Bandai WonderSwan
  - Commodore PET
  - Commodore VIC20
  - Commodore Amiga
  - Commodore 64
  - Commodore 128
  - Commodore P/4
  - NEC PC-FX
  - MAME 2003

### v1.1.2 - 3/29/25
- fixed more color bugs

### v1.1.1 - 3/27/25
- bug fixes; changed default/blue theme to be more consistent with the others

## v1.1.0 - 3/26/25
- THERE ARE NOW 6 COLORS OF THE RAINBOW TO CHOOSE FROM AS THEMES!!! https://joetemulator.rf.gd/index

# v1.0.0 - 3/20/25
- Release
- Migration from Google Sites, changed color of the emulator to match the new site's menus