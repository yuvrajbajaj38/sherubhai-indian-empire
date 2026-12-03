# SHERU BHAI: THE INDIAN EMPIRE — v0.5.1

Static Three.js prototype. Open `index.html` through a local static server or deploy the project root to Vercel.

## Controls
- Walk: WASD / on-screen joystick
- Interact / enter / exit vehicle: E / on-screen E button
- Run: Shift / RUN
- Jump: Space / JUMP
- Phone: P / PHONE
- Horn: H / HORN
- Vehicle: pointer-angle steering wheel, hold GAS/BRAKE pedals, six selectable forward gears
- Cockpit/rear camera: C / VIEW
- Rotate third-person camera: drag the game view

## Important limitations
- The five supplied character images are reference sheets, shown in the in-game Family gallery. They are not rigged 3D models. The family currently uses procedural 3D stand-ins.
- Cars are original fictional procedural meshes, not production-grade detailed vehicle models.
- Punjab geography is schematic, not to scale. Social apps and earnings are simulations.
- Admin backend, ad network integration, production animation/rigging, and full browser/device QA are not implemented.

The Business app adds four simulated businesses with upgrades and passive income. The Farm app adds six crop plots, planting, crop growth, harvesting and local save. See `FEATURE_STATUS.md` for the current implementation status.


## v0.5.3 update
- Added a phone-based Empire Missions board.
- Expanded the challenge list to 12 objectives across family requests, driving, cities, social posting, business and farming.
- Completing an objective automatically credits its rupee reward to the empire treasury; completion and reward totals persist in the local save.
- Added city navigation with selectable waypoints, live distance display and a minimap guide line; teleport remains available as a testing shortcut.\n
## v0.6.0 development update
- Expanded the schematic Punjab world from 13 to 19 named city/town locations.
- Increased terrain and camera/fog range; added countryside tree groves, ponds, roadside lights and fictional landmarks/signboards.
- Missions are now optional: the game starts in Free Roam, players can accept the next mission, stop missions, or skip a mission. No mission is forced.
- Mission rewards are paid only when an accepted mission is completed.

## Additional v0.6.0 world-life pass
- Added nine moving civilian traffic vehicles on connected city routes.
- Added 24 strolling pedestrian NPCs around town centres.
- Added a continuous day/night and dusk lighting cycle with changing sky/fog colour and sun intensity.
- Added 14 drifting cloud groups to make the open-world skyline feel less static.


## v0.7.0 character update
Five distinct procedural 3D family characters are now built into the game scene. See `CHARACTER_MODELS.md` for design notes and limitations.
