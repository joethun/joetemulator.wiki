### v3.2.3 - 11/23/26
- Add in-game save support (.sav, .srm)
- Update the duck logo to be pixel art instead of just using my profile picture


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