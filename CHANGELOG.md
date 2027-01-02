# Changelog

## v3.09.00, 3 January 2027

```
Engine, stage 1 and 2 (nothing was removed or simplified)
- Units: room for 200, 450, 750 or 1,000 figures on the screen, by "Model quality" (was 12, 28, 54, 84, and 2 to 7 in each part of the screen). Figures of the same kind are drawn together. Devices that cannot do that draw them as before.
- Map memory: the painted land that is kept grows with the device (was 72 MB on most). A second trip round the world repaints about half as much.
- Model memory grows with the device as well.
- New in Settings: "3D units for": every army, mine with allies and enemies, or only mine. It replaces "Adaptive military rendering", which took units away by itself.

Units
- Tanks, lorries and carriers are about 40% smaller. Soldiers keep their size. (iris)
- Armies close together step aside instead of hiding each other.
- Fixed: units whose model was still loading stayed hidden until something moved or a turn ended.

Map
- Fixed: the gold outline of a pressed province slid away from its borders when zoomed in. (iris)

Updates on phones
- "Not installed" now says why: window closed, Play Protect, unverified developer, or Android's own words. (Breaux, Leon Trotsky)
- The permission to install apps is asked for before the work, not in the middle of it.
```

## v3.08.12, 3 January 2027

```
Black squares on the globe (reported by Stalkerz)
- Fixed: parts of the globe stayed black, in the country selection and in a campaign. The game now looks at every square of land after painting it. An empty one is painted again by itself.
- If a device keeps losing squares, the globe is painted in smaller and simpler steps, and as a last resort by the older painter that keeps nothing.
- The log names the device and the lost squares, so a bug report shows what happened.
```

## v3.08.11, 2 January 2027

```
Icons
- Changed: clean, sharp versions of the old icons for People, Growth, Stability, Unrest, Output, Development, Happiness and Value.
- Changed: the same for Move, Mobilize, Build, Move To, Next Turn and Armies, also in The Works.
- Changed: vassals have a shield with a crown in Economic Command.
```

## v3.08.10, 2 January 2027

```
Freeze
- Fixed: the game could stop answering ("OpenJDK Platform binary is not responding") when a turn was calculated while the economy window was open. The fault came with the new contracts in v3.06.00.
- Fixed: other lists a turn can hold are protected the same way.
```

## v3.08.09, 2 January 2027

```
Workshop
- Leaders, generals, agents, astronauts, countries, flags and unions are galleries with pictures, no longer lists. Letters A to Z on the side.
- The search answers with every letter you type, by name or by country. The lag is gone: the files are read once, not again for every search.
- New editors for leaders, generals, agents, astronauts, countries, flags, service ribbons and unions. Portraits, patterns, symbols and countries are chosen from pictures. Symbols are moved by pulling them on the flag.
- "Countries of the game" can be opened from the Workshop (colour and ribbon).

German civil war
- Norwegen and Niederlande take no side and join no alliance. In running games they leave and make peace.

Diplomacy and economy
- AI countries no longer offer defensive pacts, non-aggression pacts or guarantees. You can still ask them.
- Economic policy Growth: up to 9 growth contracts and 5 construction orders on offer, 12 contracts at once (was 4, 3 and 8).

Country window
- 35% of the screen instead of 45%, larger text, no gap on the left, buttons in line.
- No remains of Chinese letters behind "National Spirits" and "Regional Orgs".

Updater
- Once the new version has started, it deletes the older Helios versions in the game folder and what their downloads left in helios_update. Only files with the exact release names; saves and other files stay.
```

## v3.08.08, 2 January 2027

```
Top bar
- The bar with research, production, armies and menu is back. It vanished when "Window Style" in Settings was changed. It now stays with both styles.

Reported by ?????????
- Backing a side in a proxy war no longer gives a defensive pact that drags you into the winner's other wars. You get a non-aggression pact, passage and trade. Running games are fixed too.
- DEFCON, tension, UN, markets, old headlines and nuked cities no longer carry over into a new game.
- Province stability no longer counts the fallout of the last game.
- The siren stops in the main menu and at the start of a new game.
- The rain behind the desk costs less on slow devices. The room stays sharp.
```

## v3.08.07, 2 January 2027

```
- New handshake icon (two gripping hands) for vassals, tribute and pacts.
- Everything from v3.08.06, with the Android 11 fix and Make_Android_APK.bat, is in it.
```

## v3.08.06, 2 January 2027

```
Android
- Fixed: "INSTALL_PARSE_FAILED_NOT_APK" and "Failed to load asset path" on Android 11 and older. Those phones see only 65,535 files of an app, Helios has more than 90,000. The small files now lie in one.
- New for the PC: Make_Android_APK.bat. Drag your APK onto it and get a signed one for every Android from 8 on (see INSTALL.txt).
- Updates inside the game on phones put the small files into one as well.

Economic Command
- New handshake icon for vassals and tribute, larger and clearer.
- The bands of the budget have smooth edges and end softly.
- Politics, recruits, construction, space and "Other" have their own icons in the budget.
```

## v3.08.05, 2 January 2027

```
Research costs money
- Every technology has a price. It stands under each open one and beside "Start research": in all, and per turn.
- The price follows your country's income. It is paid turn by turn, and booked under Research in Economic Command.
- No money? The work goes on at half speed. Computer countries pay by the same rules.

Three trees: Military, Economy, Research
- Economy: new lines Factory Expansion, Automation, Oil Processing, Rubber & Plastics, Civil Construction, Social Housing, State Planning.
- Research: new lines Electronics, Data Networks, Universities, Public Health.
- New effects: cheaper research, cheaper buildings, faster population growth.
- From 1962 on you choose one: Mass Production (more income) or Batch Production (modern gear costs less to keep).

Old saves work. Every country gets the early boxes of the new lines.
```

## v3.08.04, 2 January 2027

```
Updates
- New button "Reload the game" in the main menu as soon as an update is loaded. PC: the game closes and starts again. Phone: Android asks once, then press Open.
- "Later" puts it away. It stays at the foot of the menu.

Phones
- "Problem parsing the package": before the update is put together, the game now asks Android with a small sample which form of the package it can read, and uses that one.
- After a refusal the next attempt starts with another form.
- "Copy report" and "Bug report" name the forms that were tested and what Android answered.

The installer that runs is the one of the version already on the phone. If the update from 3.08.03 or older to this version is refused, put it in by hand once (see INSTALL.txt).
```

## v3.08.03, 2 January 2027

```
Project Helios v3.08.03

The Works
- All icons are the game's old ones: the tabs, Build, Special, Decrees, Army, Land, Mobilize, Reinforce, Regroup, Disband and Production.
- Mobilize shows the old signs for infantry, motorized, mechanized, armored, artillery, marine, mountain and airborne.

Bottom bar
- Old icons for Move, Mobilize, Build, Move To, Reinforce all, Armies and the province figures. The face for happiness changes with the mood again.

Main menu
- Removed the extra page with New Game, Continue Game, Load Game, Tutorial and Achievements. Back now leads straight to the main menu.
- "Other Modes" keeps only what the main menu does not have: choosing a map and Age of Civilizations.

Phones on 3.08.01 or older need this version put in by hand once (see INSTALL.txt). From 3.08.02 on, updates load inside the game.
```

## v3.08.02, 2 January 2027

```
Project Helios v3.08.02

Fixed
- Phone: "Android refused: INSTALL_PARSE_FAILED_NO_CERTIFICATES". The package held more than 65,535 files, and Android 12 to 14 stopped reading at that number. The package now says its true number of files where Android looks for it.
- Phone: Android 11 and older get a form of the package they can read.
- Phone: when Android refuses an update, the reason is shown short enough to read.

Important for phones
- This version has to be put in by hand once. The faulty installer is part of 3.08.01 and older, so it cannot load its own repair. See INSTALL.txt, "The short way".
- Nothing else changed since 3.08.01.
```

## v3.08.01, 2 January 2027

```
Project Helios v3.08.01

Fixed
- Marching American infantry had a stretched, twisted leg. Repaired, and the same fault in Mexico's and two other infantry models.
- Phone: the country selection disappeared or faded in again and again.
- A country tapped on the map is now also the one you play. Before, the flag next to "One player" stayed the old one.

Country selection
- The sun no longer follows the camera. Even daylight everywhere, and the map is not repainted at every move.
- The country list stays open, rows no longer fade at the edge, the red marks are larger.
- Pictures behind the leaders are less blocky.

Phone
- Coming back to the game asks for the wide screen sooner.
```

## v3.08.00, 2 January 2027

```
Project Helios v3.08.00

Contracts
- Every growth contract now builds a works: steelworks, power station, shipyard and more. It pays money every turn for as long as you hold the province.
- The economy of the provinces around it really grows, by 5 to 14 percent, and development comes on top.
- Each offer says what it brings every turn and after how many turns it is paid back.
- Economic Command shows "Our works" with the income of each one. The treasury forecast counts it.
- Limit: all works together bring at most half of your taxes and production. Whoever takes the province takes the works. Other countries use the same rules.

The Works
- No longer fullscreen. List on the left, live map in the middle, details on the right.
- Tap one of your provinces on the map to build there. The map can be moved and zoomed as usual.
- The old building icons are back.

Bottom bar
- New look for the province panel, Move, Mobilize, Build, Move To, Armies, terrain and Next Turn. Same teal.
- "More" is now called "Build".

Fixed
- The first line of an event or a letter could be garbled.
- Phone: the game could be squeezed upright after leaving it for a moment.
```

## v3.07.01, 2 January 2027

```
Project Helios v3.07.01

Fixed
- Phone: "Loaded, but not installed: zip64 is not supported". The APK holds more than 65,535 files, which needs a larger zip format. The installer can now read it, write it and sign it.
- Phone: the note "Printed copy, news server not reached" no longer lies over "Community" in the newspaper.

Important for phones
- This version has to be put in by hand once. The installer that fails is part of the old version, so it cannot load its own repair. See INSTALL.txt, "The short way".
- Nothing else changed since 3.07.00.
```

## v3.07.00, 2 January 2027

```
Project Helios v3.07.00

The Works, the Workshop and three new icons.

The Works (Build and Recruit, one window)
- Build: every building with level, price, effect and what it needs. Special holds the reactor, silos, airport, bunker, hospital, ABM site, chemical plant and bio lab. Decrees, Army and Land keep every order of the old menu.
- Mobilize: all kinds of divisions with picture, equipment, attack, defence and quality. Order up to ten at once. The page says how many you can equip and what is missing.
- Reinforce: fills the gaps of all divisions. You set how much money it may cost.
- Regroup: mark several divisions and send them to one province together.
- Disband: choose a province and how many soldiers go home.
- Production: equipment made every turn, what is in the depots, and when there is enough for the next division.
- Tearing down and disbanding ask for a second tap.
- "Change" closes the window and waits for the province you tap next.
- It opens from the Build, Recruit and Disband buttons of a province and from the two army tabs of the war window. The tutorial still uses the old menus.

The Workshop (Scenario Editor in the main menu)
- Eleven subjects on the right: Scenarios, Events, Map, Countries, Flags, Leaders, Generals and agents, Unions, Cities, Colours and packages, Sounds and ribbons. Your own work is listed on the left.
- It replaces the two old lists. Every editor of both lists can still be reached, and you come back to the page you left.
- Events opens the Event Studio with the scenario you pick. Flags opens the flag of a country directly.
- New: Share packs one scenario into a zip file and asks where to save it. Import takes such a file in, after checking that it is complete and made for the same map. A scenario you already have is never written over.
- Deleting a union asks for a second tap.

Icons
- Gavel, gold bars and handshake drawn again. 19 new ones for the two windows.

Fixed
- A division no longer shows soldiers who were sent home.
- Back or Escape in Economic Command, Statistics and The Works closes only that window. Before, the game menu opened as well.

Known
- The sheets behind the Workshop (one country, one leader, one union ...) keep their old look.
```

## v3.06.02, 2 January 2027

```
Project Helios v3.06.02

Player reports of 1 January (?????????) and a new style for the newspaper.

Fixed
- White peace: when a story event ends a war with a white peace, occupied land goes back to its rightful owner, on both sides. Burgundy used to keep every French province that was not on the event's own list, and the map then wrote Burgundy down as the lawful owner. In a test war 41 provinces stayed with Burgundy before, none now. Land the event hands over on purpose stays handed over.
- Marking provinces: provinces marked in Sized Province, for a new vassal or in the event editor light up in the picture of the tap, on the globe, the relief map and phones. Before, they pulsed in the colour of the ground, so the map was painted again without end.
- "Random" alliances: in 145 places the story joins two countries that are in no alliance and gives no name, and the game drew a random one. Now they carry the name the story uses elsewhere (Einheitspakt, West African Alliance, Pan-African Liberation Front ...), or join that alliance if it exists.

Checked again
- Sized Province: the country list shows real countries and a tap selects one (repaired in 3.03.04).
- Computer countries do not found or join alliances by themselves while the switch is off. Events of the story still can.

Newspaper
- All 34 articles rewritten: a news headline, a short report, then formal release notes (Added, Changed, Fixed), the cause and what is still open.

Known
- Land already lost in an older save does not come back by itself.
```

## v3.06.01, 2 January 2027

```
Project Helios v3.06.01

The updater, built anew for Windows and Android.

Why it kept saying the download broke off
- The newest release on GitHub is still 3.03.05: a 346 MB file, loaded over one single connection by the old updater. One short break and it gave up. The fixes made since then were never in a published release, so nobody had them.

Downloading (Windows and Android)
- The file comes in pieces of 4 MB, up to three at a time. A broken piece goes on from where it stopped, not from the start.
- A break is never the end any more. It tries again by itself, with a new address from GitHub if the old one has run out, until you press Stop.
- A line that hangs without an answer is cut after 12 seconds and opened again.
- If you close the game, or the phone closes it, the next start goes on with the download by itself.
- The menu shows megabytes, speed and the reason while it waits.
- Networks that do not allow pieces still get the file in one go.
- If a release has no file for your system, it says so, instead of "Invalid update information".

Windows
- Only what has changed is loaded. The rest comes from the version you are running.
- Every block of 256 KB is checked. A damaged one is loaded again by itself. The whole file is checked against the SHA-256 on GitHub.
- "Install and restart": the new version starts and the old one closes. The old file stays in your folder. If that does not work, Play_Helios.bat does it at the next start, as before.

Android
- The screen stays on while the update loads and is prepared.
- The small update file (about 13 MB) stays as it was. Android still asks you once before it installs.
```

## v3.06.00, 2 January 2027

```
CONTRACTS (Economic Command, page Contracts)
- Four kinds: Weapons, Growth, Buildings, Sell. Eight can run at once (was four).
- Weapons: infantry equipment, vehicles and artillery for our stockpile. Bought
  weapons stay, even when the depots are full.
- Growth: development, or happiness and order, for a province and its neighbours.
- Sell: allies, vassals and the sides we support in proxy wars order from our
  stockpile.
- Real companies for about thirty countries, invented ones elsewhere. Companies
  of our allies offer too. Their state gets a tenth of the price.
- Haggle over price, speed and quality. Every push costs something else and can
  make them walk away. The chance is shown.
- Pay all at once, or a part every turn for 12% more.
- Trouble: delays, useless weapons, losses on the way (blockades, closed
  straits, war), and bribes, where a letter asks for a decision.
- Computer countries buy by the same rules.

FILES: ..._Android_Update.zip is for the updater inside the game,
..._Android_FULL.zip is for installing by hand.

Saves keep working.
```

## v3.05.00, 2 January 2027

```
SPEED
- A resting map is no longer painted from scratch in every frame. Test computer
  without a graphics card: far view 7 to 14 fps, relief map 6 to 8 fps, phone
  files 12 to about 19 fps. Big wars and a moving map: about the same as before.
- Clouds are drawn on their own sheet at half size. They look the same.
- While the map moves on a slow machine, only the land may be drawn a little
  smaller, never under 75%. Names, units and windows stay sharp, and the map is
  in full size as soon as it rests. Graphics on Ultra never does this.

LOOKS
- Towns glow at night. Moving surf along the coasts by day.

SAFETY AND BUG REPORTS
- Before a new version writes over a campaign for the first time, the old one is
  kept in helios_recovery/before_updates.
- Main menu, at the foot: Bug report. One file with the log, the last actions
  and the newest campaign.

YOUR OWN FILES
- helios_mods: put flags, pictures or focus trees into a folder in there, with
  the same path as in the game, and they are used instead. HOW TO.txt is inside.
- On a computer, Ctrl+R reads changed pictures and focus trees again.

FILES: ..._Android_Update.zip is for the updater inside the game,
..._Android_FULL.zip is for installing by hand.

Saves keep working.
```

## v3.04.00, 2 January 2027

```
THE MAP KEEPS UP
- Fast scrolling no longer leaves provinces as blurred boxes until you zoom.
  What is missing on the screen is painted first, every frame, until it is done.
- A pressed province turns gold in the same moment, on the globe and on the
  relief map. Before, pressing one sent parts of the map back to be painted.
- Conquered provinces change colour without a zoom.
- Sharp edges: the seams between painted squares close by themselves.

UNITS
- The 3D units are twice as large. They keep their distance with a new grid
  that finds neighbours without comparing every unit with every other one.

TURNS
- The alliance check added in v3.03.07 no longer runs again for every
  country and province within a turn.

FILES: ..._Android_Update.zip is for the updater inside the game,
..._Android_FULL.zip is for installing by hand.

Saves keep working.
```

## v3.03.08, 2 January 2027

```
UPDATES ON PHONES
- An update is about 13 MB instead of 330 MB: only what has changed. This works
  for everybody who has v3.02.02 or newer on the phone.
- It needs about 300 MB less free room. If room is missing, the menu says how
  much.
- "Copy report" beside a failed update puts the details on the clipboard.

FILES: ..._Android_Update.zip is for the updater inside the game,
..._Android_FULL.zip is for installing by hand.

Saves keep working.
```

## v3.03.07, 2 January 2027

```
ASKED FOR BY SIORRE
- Economic Command > Empire: all vassals, their loyalty, and orders to them:
  autonomy, share of their fields, whose money they use, a levy, annexation.
  No more trade deals with your own vassals.
- Vassals count in the ranking of their overlord, more if they are loyal.
- Settlers of the overlord slowly move to his vassals.
- Annexed vassals keep stability by loyalty and by years under you.
- Fields show "Overlord (via Vassal)". You can improve them, three steps.
- Currencies: the strength follows from value and from the economy that uses
  them, vassals included. The five strongest give cheaper loans, better trade
  deals and cheaper imports.
- Closed straits cost 5% of income, 3 points more every turn, up to 35%, for
  those who need them. You can ask for them to be opened, pay or threaten.
- Contracts can be signed on their own: how often, highest price, and money
  that must stay in the treasury.
- A new vassal can be planned on occupied land. The land stays occupied until
  the war is over. Then you choose its provinces by war score.
- Air Operations (in the air window): scouting, city raids, control of a
  region, raids on industry. No division needed. Computers bomb cities too.

FIXED
- Intelligence > Agency: nothing is cut off at the bottom, the title no longer
  runs into the budget.
- Lists at the left edge stand beside COLD WAR, ALIGN, HELP and SPACE.
- Wars of a loaded save were missing in some lists of enemies.
- Contracts name the nearest town when a province has no name.

Saves keep working.
```

## v3.03.06, 2 January 2027

```
UPDATES ON PHONES
- "The download broke off" also appeared when the download was fine and a later
  step had failed. Every step now says what went wrong.
- A loaded file is kept. Another try goes on with it and does not load it again.
- A broken connection is tried again until you press Stop.
- An update needs one copy of the game less free room.

This version has to be put in by hand once more. The updater inside your
current version is still the old one.

Saves keep working.
```

## v3.03.05, 2 January 2027

```
PHONES
- ALL and ALIGNMENT: the land of an alliance should no longer turn black. Flags
  are put on the globe in a different way, and made again after you return.
- Leaving the game and coming back: the world is not squeezed into an upright
  screen any more. The screen stays dark until the phone has turned.

Saves keep working.
```

## v3.03.04, 2 January 2027

```
FIXED, AND WHO REPORTED IT
- Mnm11: tapping a province shows its panel again (Move, Mobilize, More), also
  while the army bar is open. ARMIES SHOW + opens the bar again.
- Dark_Messiah, DARKSTALIN: one error in the 3D globe no longer leaves you on
  the flat map. The globe comes back by itself. If it keeps failing, the screen
  says why.
- DARKSTALIN: phones show the portraits of the German contenders and of the
  Reichskommissare.
- Serrano: on phones, new leaders, generals, agents and astronauts appear in
  the editor's lists. The pages say which of them you are making.
- Keiisar: long country names are no longer cut off in the province panel, the
  sign on Mobilize does not cover the word, Reinforce All ends with its row.
- ?????????: the first page of the country lists is no longer full of nameless
  countries.

THE HELIOS DISPATCH
- Every article is rewritten: real headlines, leads and full paragraphs.
- The players who reported a bug are named in the article about its fix.
- New page: the roll of the seventeen bug hunters.

Saves keep working.
```

## v3.03.03, 1 January 2027

```
Money, and how people live

ECONOMIC COMMAND
- New from the ground up: the globe in the middle, your money on the left, GDP, people, technology and quality of life on
  the right. Tap a country on the globe to see its figures.
- Budget: the money runs as a river through the treasury, every band as broad as its sum. See the plan, this turn, the last
  turn or the last twelve, and how long the treasury lasts.
- Policy shows what a new tax rate or budget would do before you put it in force.
- Trade, debt, treaties, currency, contracts, fleet and air raids on the economy are all still there. Oil, gas and metal
  fields and the straits are on the globe.
- Automatic investing has limits now: how much must stay in the treasury, how much one round may take. It never runs while
  the budget is in deficit, it says why it waits, and the settings are saved.

QUALITY OF LIFE
- New page: how people live in every country, out of 100. Made of earnings, living conditions, public goods, freedom,
  contentment and safety, all from the game's own numbers. It shows the best and worst countries and provinces. It is a
  reading only, it changes nothing in the game.

STATISTICS
- New as well: GDP, people, living, army, science, land, stability, alliances, comparison of up to six countries, trends
  over time. Everything the old window had is in it.
- Alliances fly their flags on the globe and can be compared with each other.

FIXED
- "Isn't responding" on phones: Android no longer waits for the game while it loads, turns the screen or goes to the
  background, and the game is no longer killed after four seconds when you leave it during loading.
- The budget graph showed an old number instead of the treasury (1K instead of 52,581).
- The growth index was partly made up by the investments themselves. It is measured now.
- Help in a world crisis could never be used. It works now.
- Three kinds of inflation took money without saying so. They are shown together, with the reason.

ALSO
- The newspaper in the main menu has an X. It comes back with the next version, or when you tap its name.
- 44 new brass icons.
```

## v3.03.02, 1 January 2027

```
All in, or not

ALLIANCE VOTES
- An alliance can vote on going all in for one side of a foreign war. If more than half agree, every member that said
  yes sends its own money, rifles and a division until the war ends. In South Africa that is not only the USA any more:
  Canada, Australia, New Zealand and others come too.
- Governments have reasons: trust in the leader, friendship, a rival to stop, distance, an empty treasury, their own war.
  One such commitment per alliance at a time. Computer leaders call votes themselves.
- New page ALLIES in the war room: the votes, the reasons, what was sent, and our own share (nothing, money and rifles,
  a division too). Smaller alliances find it under Members, Forces. If you are asked, a letter comes.

FOCUS TREES
- New or rebuilt trees for Germany, Japan, Italy, the USA, ten countries of South America and 30 Russian and Siberian
  states, in the old look and with effects that fit the size of the country.
- Fixed: a focus that declares a war did nothing while wars between computer countries were switched off.

ALSO
- Computer countries do not found or join alliances on their own any more. Events of the story still do. You can switch
  it back on in the settings.
- "Save game?" and the other yes or no questions look like the menu in a campaign too.
```

## v3.03.01, 1 January 2027

```
One globe for everybody

- The alignment map is the globe of the four great alliances now: the same land, borders, glow and stars. The old
  coloured campaign map is gone. Choosing "Foreign alignment" among the map modes opens the globe.
- Tap a bloc: the globe turns to it and shows it alone. Tap a country: a card tells where it stands.
- Foreign alignment and the window of every smaller alliance are built from the pieces the windows of the OFN, Pakt,
  Sphere and Triumvirate share: leader card, value tiles, group buttons, members with flags, "Next move" and the
  question mark with a guide.
- Twelve window styles to choose from under "Name, flag and style": Free Nations, Pakt, Sphere, Triumvirate, Red, Gold,
  Purple, Steel, Orange, Ice, Olive and Black. Communist alliances start in red. The great four are locked to their own.
- Flags on the globe, waving: on OFN, Pakt, Sphere, Triumvirate, ALL and Alignment every alliance flies its flag over its
  members' land. Smaller alliances fly their leader's flag until they choose one.
- Fixed: the globe did not show how close a country is to a bloc. Members are bright now, partners, friends and contacts
  paler step by step, and countries that follow nobody are dark.
```

## v3.03.00, 1 January 2027

```
The Balance of Power

FOREIGN ALIGNMENT
- New window ALIGN (left edge, or the tile ALIGNMENT beside the alliance globes) for every country outside the four
  great blocs: Countries, Agreements, Letters, Rules, and Alliance if you belong to one.
- Every country has an alignment toward every bloc, in nine stages from Hostile to Member. It follows from relations,
  ideology, trade, borders, dependency, wars and what was done to each other. Each country page shows the reasons.
  Membership is a separate, signed thing.
- New map mode "Foreign alignment", on the globe and on the flat map: legend, card of the country you tap, and one bloc
  alone when you tap it.

DIPLOMACY
- 36 agreements with a real effect: loans with instalments, aid, investment, concessions, sanctions, embargo, arms,
  advisers, volunteers, guarantees, access, pacts, mediation and more. What cannot be signed says why.
- Requests are answered next turn by letter: accepted, a condition, a smaller sum, another offer, later, or no, with the
  reasons. Ask to Join is really decided by the alliance. You can invite countries and they can ask you.
- Dependency: debts, weapons, firms, concessions and advisers count, and it falls again when you pay and diversify.

THE COMPUTER
- Each great power has its own goals and acts with a reason, a price and a pause. No random alliances.
- Help comes when something happened (an attack, a crisis, a broken budget) and is paid from real stocks and treasuries.
  Loans, conditions, foreign troops and wars always need your word. Under "Rules" you can allow the rest.

ALLIANCES
- Any two willing countries can found one. Its window: Overview, Members, Diplomacy, Forces, Economy, Identity.
- Identity changes name, short name, flag and colour, also for OFN, Pakt, Sphere and Triumvirate. Votes, succession and
  events go on working.
- New tab rows in all alliance windows.

PICTURE LIBRARY
- All 7,734 flags of the game are now in the event editor's library, under "Flags", with search. The alliance window
  uses the same library.
- Fixed: importing a picture failed on phones, because the app may not write into the shared folder. It now uses its own.
- Fixed: 16-bit PNG and very large photos could not be imported. They are converted now.
- PC cannot read WebP and says so. Android reads it itself.

ANDROID
- This version has two code files, classes.dex and classes2.dex. The update inside the game handles both. If you install
  by hand, add both.
```

## v3.02.06, 1 January 2027

```
Battles that count, cheaper divisions, downloads that do not give up

BATTLES
- Fixed: the window after a battle said "1 against 24,026, lost 1". The battle was fought with everybody, but the
  window counted the last man the old rules leave behind. It now shows the men who fought and the men who fell.
- Battles cost about two and a half times as many men, for both sides and for computer countries too.
- The window has no box any more: flags, losses, strength, how long it took and why it ended. A province nobody
  defended says so.

DIVISIONS
- Mobilizing costs half the money, for every kind of division and every country.

UPDATES
- A download goes on where it broke off, by itself, and also after Stop or after closing the game. Before, one short
  break threw everything away.
```

## v3.02.05, 1 January 2027

```
Marching divisions, one painter for the globe

- Divisions that march out close together no longer stand inside each other: one goes on a little along its road until
  there is room.
- "Globe Beauty: Off" has the same painter as the other settings. It is the plain ground of "Low" without clouds.
  Its old painter pushed the last picture about while the map moved.

KNOWN
- Lorries and tanks of one column can still stand very close.
- "Off" gains a little speed while the map moves (14 to 16 pictures a second on the test computer) but loses some
  while it rests (39 to 17), because it no longer shows one old picture again and again.
```

## v3.02.04, 1 January 2027

```
Engine V3, second stage: units that look like equipment

- Soldiers are a third smaller beside tanks and lorries. They are still a little larger than life, or you could not
  see them.
- Painted steel has depth now: gaps and joints are darker, edges are worn to bare metal. Cloth shows its folds.
  Same models, same pictures.
- Figures that are small on the screen, and all shadows, use a lighter list of triangles of the same model.
  In the test scene 28% fewer triangles for the figures.

KNOWN
- Political colours are still part of the painted ground. Instancing and texture atlases are not in.
```

## v3.02.03, 1 January 2027

```
Updates inside the game on phones

- Phones download an update in the menu, with the same line as on a computer. The game checks the file, puts it into a
  copy of its own APK and hands that to Android, which asks once. Saves stay.
- The APK needs two lines in AndroidManifest.xml and Android's public test key (MT Manager's usual one). INSTALL.txt
  tells how. An APK without them opens the download page, as before.
- Phones look for the Android zip of a release, no longer for the jar.

KNOWN
- The installation itself has not run on a real phone yet. Keep a copy of your APK and your saves.
```

## v3.02.02, 1 January 2027

```
Questions without a box

- The yes-or-no questions outside a campaign ("Exit the game?") lost their box and stripes. The words stand in a soft
  shadow across the picture, with the menu's brass needle and star.
- The download page and the links in The Helios Dispatch open at once. The game no longer asks first.

UNCHANGED
- Question windows inside a campaign, and everything else from v3.02.01.
```

## v3.02.01, 1 January 2027

```
Updates on phones

- Why phones said "The system blocks the connection": Helios is put into your own APK, and an APK may only go online
  when its AndroidManifest.xml asks for the internet. The mod cannot give itself that permission.
  INSTALL.txt in the Android pack now has the line to add (step 3).
- Without that line the menu now says "This app has no internet permission", and a tap opens the download page in the
  browser. It no longer asks the server again and again.
- On a computer the same trouble now reads "A firewall blocks Java".
- Opening a web page from the game on Android 11 and newer no longer depends on a question the phone may answer wrongly.

UNCHANGED
- Everything else is v3.02.00.
```

## v3.02.00, 1 January 2027

```
Engine V3, first stage: conquests, real size of units

CONQUERED PROVINCES
- Fixed: on phones a conquered province stayed in its old colour until you zoomed in and out. The map is painted in
  squares, and a square was only renewed when a speed measured at the start allowed it. Phones measure far too slow.
  Zooming paints everything at once, which is why it helped. Now every visible square that is out of date is painted
  within a few pictures, on the globe and on the relief map.
- The bright cover over new conquests from v3.01.59 is gone. Occupied land has its old stripes again.

UNITS
- Fixed: on phones tanks and soldiers were only faint shadows while the map stood still. They are solid now.
- A tank has one size in the world. Come closer and it gets larger, go away and it gets smaller. Before, it stopped
  growing at 150 pixels, so it shrank on the ground the closer you came.
- Figures no longer lean towards the camera. Men stand upright, vehicles lie on the slope of the ground.
- Units stand at a fixed place in their province and no longer slide when you zoom.
- Hills in front of a unit hide it.
- Two figures no longer stand inside each other.
- Too small to see: the figure goes, the counter stays. From further away, where no counters were shown before, divisions
  close together now share one counter: your own, your allies' and your enemies' in a war.

GRAPHICS
- Low paints the land at 70% and Medium at 85% of the screen, High and Ultra at 100%. Borders' colours, names, counters
  and units stay in full size. The size no longer changes with the speed of the last second.
- The border check runs when a province changes hands, not eight times a second.

ANDROID
- The pack can hold more than one classes.dex. This version still needs only one.

KNOWN
- "Globe Beauty: Off" still uses the old way of painting.
- Where divisions stand very close together, some have only a counter.

UNCHANGED
- Saves, settings, main menu, country selection, models.
```

## v3.01.59, 1 January 2027

```
Country selection without boxes, units and conquests fixed, clearer updates

UNITS
- Fixed: a tank division turned into infantry when it got an order. The figure asked the province for its type, but
  marching men have already left the province. It now asks the division itself: standing, marching, during the turn,
  on arrival and after loading a save.
- Fixed: flickering. Two neighbouring divisions took turns in front of each other, and the automatic quality aimed
  at 120 pictures a second, so it kept stepping down on 60 Hz screens.
- Fixed: you could see inside the tanks. Figures are now solid and drawn as one picture of their own.
- Fixed: on both flat maps, marching armies stood in the wrong place or were bare numbers when zoomed in.
- Steel looks dull and dirty, cloth looks like cloth. No shine. Soft shadow where they stand. Same models as before.

CONQUERED PROVINCES
- They change colour at once, from every height, on the globe and on both flat maps. Before, it took 15 seconds or more
  in the test.
- New conquests keep a thin outline for two turns. Provinces too small to see carry a small flag.

COUNTRY SELECTION, SCENARIOS, OPTIONS
- No more wall of flags and no panels. The blocs are a list along a brass needle. Press one and its countries open.
- Portraits fade into the picture. The globe stays in the middle and is always in daylight here.
- A scenario fills the screen with its picture and story. Nothing loads until you press "Open this scenario".
- Options, Map modes, Load Game, Select Map, map scale and Random Game have the same look.
- All information and functions of v3.01.58 are still there. The main menu is unchanged.

UPDATES
- The line at the bottom of the menu says what is going on: Checking, Up to date, Update available, Downloading,
  Verifying, Ready to install, No internet, Server unavailable, Limit reached, Check failed. With Retry.
- It tries again by itself after 30 seconds, 2 minutes and 10 minutes.
- The downloaded file is read again from the disk and compared before it is offered for installing.
- Every step is written to helios_update/log.txt.

KNOWN
- With many divisions close together at the nearest zoom, a picture took up to 15% longer in the test without a
  graphics card (Quality High). Medium and Low use a smaller picture for the figures.
- A scenario without its own page (editor scenarios) shows only its name, date and author.

UNCHANGED
- Saves, settings, main menu, newspaper, scenario editor.
```

## v3.01.58, 1 January 2027

```
Country selection, scenarios and Games screen redesigned

COUNTRY SELECTION
- A wall of flags in six groups: OFN, Einheitspakt, Russia, Co-Prosperity Sphere, Triumvirate, non-aligned.
  Press a flag or a country on the map, and the map turns there.
- The file on the right shows leader and portrait, government, ideology, ruling party, elections, alliance, overlord,
  capital, population, economy, technology, stability, world rank, allies, subjects and enemies.
- Three more pages: History, People, Campaign (special mechanics and problems).
- 50 countries of Brave New World have written pages. A red mark on the flag shows which.
- Difficulty, DEFCON, players and Play are always visible at the bottom.

SCENARIOS
- All scenarios on one sheet: date, number of countries, blocs, crises, background. Nothing loads until you press Open.

GAMES SCREEN
- No more boxes. The list stands along the needle beside the turning globe.
- Load Game, Select Map, Options, Map Modes and Random Game have the same look.

FIXED
- A loaded game opened over the north pole. It now opens over your capital.
- Names of countries behind a panel no longer appear on top of it.

NOT SHOWN, BECAUSE THE SCENARIO HAS NO DATA FOR IT
- Military strength: armies are empty until a campaign starts. The world rank is shown instead.
- Elections, where no date is known.

UNCHANGED
- Saves, updates, both flat maps, the globe, scenario editor.
```

## v3.01.57, 1 January 2027

```
Main menu, newspaper and loading screen redesigned

MAIN MENU
- The side panel is gone. The entries stand in the shadow of the painting, along a brass needle from the
  Helios emblem. Its star moves to the entry you point at.
- Three groups instead of one list. Continue Campaign is the largest, with the flag, country and date of the newest save.
- Ten new symbols, cut like the letters of the logo.
- Seven paintings, each placed so its subject stands between the newspaper and the menu.
- Moving picture, frame rate and test versions are under "Menu options" at the bottom.

THE HELIOS DISPATCH
- The newspaper has a name, a masthead with the emblem's sun, an issue number and its own period typefaces.
- The lead story runs across the page with a photograph. Smaller news runs in two columns.
- Photographs are screenshots from the game, printed in fine dots. All headlines were rewritten.

LOADING SCREEN
- One painting. The sun travels along a line across the screen: that is the progress.
- The four marks are the four parts of the work. The numbers come from the loader itself.

UNCHANGED
- Updates, Continue Campaign, all ten menu entries, saves.
```

## v3.01.56, 1 January 2027

```
The players' reports of 31 December: why they happened, and what changed

1  SOFTLOCK WITH THE PROVINCE STABILITY MAP (Serrano, Chile, video)
   Why: with a map mode that has a list on the left (stability, population ...), a Helios window such as
   Cold War or Research opened but was never drawn. An open window hides the side buttons, the army bar and
   Next Turn and takes every tap, so nothing worked. Only Nuclear Plan is drawn by a different part of the game.
   Now: an open window is always drawn, and its X works.
2  EMPTY TOP BAR, BUILDING LIST OVER THE MAP ("Uh, what", Spain, and the Portugal screenshot)
   Why: the rows Bunker, Hospital, ABM Site ... were also added to the main panel when the game believed you
   were building in province 0. It believes that at every start, and province 0 lies in Iberia. So Iberia,
   Spain and Portugal always got it. The panel became too tall, could be scrolled, and the icons slid away.
   Now: those rows only go into the building list.
3  3D MAP FORCED ON (55623, mobile)
   Why: every new game switched to the globe and saved that over your setting. Map Display also only
   counted after a second button further down.
   Now: a new game keeps your map, and Map Display counts when you leave the settings.
4  "NOT RESPONDING" (55623, mobile)
   Why: the game does long work inside a tap, for example PLAY. The next tap had to wait for it on Android's
   own thread. After 5 seconds Android shows that message.
   Now: taps no longer wait. Loading takes as long as before.
5  NO WAY BACK FROM THE VANILLA UI, UI SCALE DEAD (Max, mobile)
   Why: both need a restart, but Android keeps a closed game in memory with its old settings.
   Now: Exit Game really ends it. Change the setting, press Exit Game, open the game again.
6  MESSAGES OVER THE ARMY BAR ("Wrong layering")
   Now: they stand above the bar. Disbanding an army was fixed in v3.01.55.
7  "?" INSTEAD OF A FLAG (Portugal screenshot)
   Most likely: the flag pictures are missing in that APK. They load correctly here.
   Now: the Android version brings 1,553 spare flags and uses one when the APK has none.

ALSO
- The turn timing and "Map mode 9: 4875 provinces recoloured" no longer appear on the screen.
```

## v3.01.55, 1 January 2027

```
Ten bugs from the testers: why they happened, and what changed

1  RESEARCH WOULD NOT CLOSE
   Why: a finger that slipped by about a millimetre counted as dragging the sheet, so the tap was ignored.
   Now: phones allow a normal finger. Back (Escape on a computer) closes it too.
2  WARS THAT NEVER ENDED
   Why: only a signed treaty took a war off the list. White peace and collapse did not.
   The reports, planes and bombs read that list.
   Now: finished wars are removed every turn, and pending treaties stay correct. Old saves clean themselves up.
3  SCENARIO EDITOR
   Why: "Create new" empties the list of countries. The game then searched for a random country
   without end and gave up silently. That also blocked Back.
   Now: the search ends. Scenarios open, and Back leaves the editor.
4  SELECT / ADD CIVILIZATION DEAD
   Why: the page's frame covers the whole screen and swallowed every tap meant for the list under it.
   Now: taps reach the list. Scrolling, letters and selecting work, also for vassals.
5  SETTINGS STUTTER
   Why: the whole 3D globe was painted again behind the page in every frame.
   Now: it is painted once and shown as a picture until you press something.
6  PLANES STUTTER ON A STILL MAP
   Why: with a still map some frames painted the ground and others left it out, and fast phones
   sometimes did not ask for the next frame.
   Now: every frame takes the same path while something moves.
7  ARMIES COULD NOT BE DISBANDED
   Why: a minus where a plus belonged, so the second tap never counted. The question also
   appeared behind the window.
   Now: the button itself says "Tap again to disband", for 6 seconds.
8  ECONOMY HAD NO CLOSE BUTTON
   Now: Economy, Parliament and the nuclear arsenal have an X.
9  ECONOMIC SPHERES DID NOTHING
   Why: the look of a button was also used as the rule "OFN members only", and all sphere buttons
   had that look.
   Now: every country can use them.
10 LAYOUT BROKE WHEN THE PHONE WAS TURNED
   Why: the layout is measured once, at the start.
   Now: the screen stays the way it was when the game started.

ANDROID
- New phone version with everything from v3.01.28 to v3.01.55. Install steps are in the zip.
```
