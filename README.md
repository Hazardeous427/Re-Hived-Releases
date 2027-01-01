# AVP: Re-Hived

Re-Hived is my take on Aliens versus Predator: Extinction for PC. You can play all three campaigns solo or share command with teammates. Split a Marine squad, raise an Alien hive together or send separate hunting parties out from the same Predator Shrine.

This is an unofficial fan project for Windows 64-bit. This repository is where I share playable builds and collect feedback.

Downloads · What's changed (#whats-changed) · Skirmish (#skirmish) · Co-op (#how-co-op-works) · Controls (#controls) · Report a problem (#feedback)

> Alpha 1 supports solo play, AI teammates and online campaign co-op for two or three players. You can also try multiplayer Skirmish. It’s experimental, and there’s no LAN mode. The Predator campaign is a work in progress.

## Getting started

You’ll need a disc image of your own European PS2 copy (SLES-51792) or American (SLUS-20147) and about 1 GB of free space. This build only supports that edition. Installation runs offline.

1. Get Re-Hived-Alpha1-Disc-Win64-R7.zip under Assets on the Releases page. Extract it to a short path such as C:\Games. Leave ReHived-PC.zip closed and keep the Codecs folder alongside ReHivedSetup.exe.
2. Run ReHivedSetup.exe. Click Browse… and select your BIN, CUE or equivalent ISO. You can use the BIN directly. If you select the CUE, keep the BIN in the same folder. Check Disc tests the conversion without installing the game.
3. Pick a new folder for the game and click Install Game. Once verification finishes, click Open Game Folder. Run ReHived.exe in that folder. You only need your disc image for installation.
4. Open Options → Controls to choose QWERTY or AZERTY. The installer, setup guide and game menus are in English.
5. Choose Start Campaign, pick your faction, then Solo, 1 Ally or 2 Allies. Those allies are AI commanders. Pick a difficulty and any mission, then press Enter at the briefing.

You can jump straight into any mission. There are no mid-mission saves yet. In a single-player game, press Space to pause. F5 restarts the mission.

## What's in it ?

- Three campaigns, 21 missions. Play on Easy, Normal or Hard. Starting forces, enemy patrols and reinforcements can change with difficulty and team size. I REALLY recommend you play on ‘Hard’ mode if you’re playing in co-op mode !
- A second version of Rival Brood. Choose Classic or Re-Hived. The expanded map has longer routes between hives, Marine patrols, wildlife that can return and a generator you can destroy to open shortcuts and disable linked sentries.
- AI teammates with their own armies and budgets. They can scout, fight, gather resources and answer requests on the minimap. Enemy Marines can repair processors and call in troops. Alien hives can bring hosts home and grow their forces.
- Mouse and keyboard orders. Queue commands, set control groups and stances, or switch between marching in formation and letting everyone move at their own speed.
- Battlefield information. Team markers show who commands each unit. Silhouettes help you spot detected units behind scenery. Predators have a separate energy arc below their health ring. The minimap marks objectives and team requests.
- More ways to learn the game. The Field Guide shows basic orders. The Bestiary covers all three factions. Hover over a unit or its upgrade arrow in the faction panel to see what it does. Available upgrades depend on the mission.

## AI Works.
Now, there's something I want to be completely transparent about :
The entire codebase is vibe-coded using AI. I know this might not be everyone's cup of tea, and I completely understand that.
I'm not a programmer, and without these tools, this project probably wouldn't exist :/

While a few UI elements are currently AI placeholders, I'm working on the visual side myself and intend to replace those placeholders over time.
I've already worked on some graphical improvements. Nothing groundbreaking, but it definitely makes a difference when playing on a 1440p or 4K monitor compared to the original game, lol.

The game design, concepts, new features, gameplay decisions, balancing, visual work, and playtesting are things I personally handle. I'm also trying to stay as faithful to the original game as possible.


## Skirmish

Choose Skirmish on the main menu to play against the AI. To challenge friends, use Multiplayer → Play online → Host a game → Skirmish. You can also use Play on this PC in separate windows. Everyone needs the same build.

Choose Marines, Aliens or Predators on any of the 12 maps. Want a Predator duel or three rival hives? Everyone can pick the same faction. Each player has their own army, budget, reinforcements and fog of war.

- 1v1 is a duel.
- 1v1v1 is a free-for-all. Invite a third player or let the host choose an AI opponent and set the difficulty to Easy, Normal or Hard.
- The host picks the map, starting resources (250, 500, 750 or 1,000 per player) and a population limit.

| Population preset | Marines | Aliens | Predators |
|---|---:|---:|---:|
| Small | 24 | 32 | 6 |
| Standard | 48 | 64 | 12 |
| Large | 72 | 96 | 18 |

The preview marks each start with a faction letter and a player number. M means Marines, A means Aliens and P means Predators. For example, P2 marks the second player’s Predator camp.

AI opponents have the same limits as human players. Choose your faction in the lobby and click Ready. Click Not ready to change your pick. Once everyone is ready, the host can select Start game.

Marines reserve credits as soon as you add a unit in Tab. Click its seat to get the credits back. Closing Tab keeps the reservation. Choose Call dropship to send the order. Each Marine camp starts with one ATMOS station and a landing zone. Scout near neutral stations to discover extra landing zones. The dropship uses the known zone closest to the CommTech who calls it. Send a CommTech to repair a neutral station for extra income. After its reserve runs out, each operational ATMOS station pays 2 credits per second in Skirmish.

Aliens can have one Queen per hive. A royal egg costs 300 credits in Skirmish. If she dies, a Praetorian can start the next royal cocoon. If the cocoon is destroyed, another Praetorian can try again.

Predators start near two herds, each with two Rynths and two Kurns. Hunting all eight animals earns 140 honor and collecting every skull adds another 280. Other players can get there first.

Rynths and Kurns return five minutes after death if their spawn is clear and out of sight. Watch out for mercenaries at the jetty and wreck on Mangrove.

The last player standing wins. Press Enter to chat with everyone while you’re still in the fight. The game keeps running while you’re in the menus. Leaving during a match ends it for everyone.

## How co-op works

Everyone plays the same faction and works toward the same objectives. You control your own units, keep your own selection and manage your own population limit. The way you help each other changes with the faction.

| Faction | Yours | Shared with the team |
|---|---|---|
| Marines (#marines) | Squad, credits, upgrades and seats on the dropship | ATMOS processors, discovered landing zones and the dropship |
| Aliens (#aliens) | Brood, credits, incubation slots and military upgrades | Empress, eggs, hosts and hive research |
| Predators (#predators) | Hunters, honor and reinforcement orders | Shrine, class upgrades, vision modes and trophy objectives |

To play online, use the same build on each PC. Open Multiplayer, enter a nickname and choose Play online. Epic Online Services uses a device identity, so each online player needs a separate PC.

1. One player chooses Host a game. Select the mission and difficulty. Pick 2 players, 2 players + 1 AI or 3 players, then Create game.
2. Other players use Find a game → Join. Everyone clicks Ready, including the host.
3. The host clicks Start mission. Press Enter on each PC to finish the briefing.

Room names are public. If you want to play privately, set a password just for that game and share it with your friends privately.

Testing on a single computer? Launch one window per player, choose different names and select Play on this PC in every window. This option only finds games running on that computer.

Right-click the minimap to Request help or use My plan to tell your teammates where you're going. Press Enter to chat with human players. The game keeps running while menus are open. If someone disconnects, create a new game. After a win, the host can choose Next Mission to keep the team and difficulty together.

### Marines

Keep the CommTech alive. Right-click a damaged ATMOS processor with a CommTech to repair it. Working processors pay every commander. A Medic can heal a teammate's soldiers, and a Synthetic's blue scanner echoes can warn you about movement beyond your sight.

Open Tab to buy reinforcements and vote for a landing zone. Your credits and population are committed when you order. Click a reserved seat before takeoff to cancel it and get a refund. The team shares one flight, but each commander has their own seats.

| Per commander | Solo | Duo | Trio |
|---|---:|---:|---:|
| Population limit | 48 | 16 | 12 |
| Seats per flight | 6 | 4 | 3 |
| Credits from 120 produced by ATMOS | 120 | 80 | 60 |

In co-op, the first flight is scheduled after 30 seconds, then every 60 seconds. Scout new landing zones to unlock them for everyone. Press Home to find a known landing zone. A spotted enemy within 14 metres can block a landing, so cover the approach. The eligible zone with the most votes wins. If none are clear, the dropship waits and you can still change your order.

Lost your CommTech? You keep your squad and income. A teammate can buy a replacement for you. Check the recipient shown before ordering. The buyer pays and uses a seat, while the recipient gets the unit and uses their own population.

### Aliens

One host can grow every player's army. A normal infestation gives each commander a larva of the host's type, subject to population and incubation space. Even if you lose every adult, you can get back into the fight through the next births.

- Select a healthy hauler and press O to search for hosts. You can also right-click a suitable body to collect it. Press X to drop a load. A Drone can plant a hive node with R.
- Once the shared Empress is established, she lays eggs and can defend the nest. Select her and press F to sponsor a royal egg for 600 credits where available. A successful royal infestation gives each commander a Praetorian. The sponsor can cancel a pending order with G.
- Open Tab to check upgrades. For shared hive research, each click on the arrow contributes 100 credits. Anyone can finish funding it. Military upgrades stay personal.
- To move the hive, select the Empress, press R and right-click a clear, explored site at least six metres away. Your proposal counts as a yes. In multiplayer, two human yes votes are enough, even with three players. Teammates have 20 seconds to respond.

### Predators

A kill alone won't earn you the skull. Right-click a marked body or press O to collect skulls automatically. A trophy counts once your hunter finishes collecting it. Press R to cloak a hunter who has that ability and F to heal. Watch the energy arc under the health ring.

- Reinforcements. Open Tab and fill up to six slots. Click a filled slot to remove it. Closing the panel confirms and pays for the whole order. The pods launch together and the new hunters belong to the buyer. The host controls the Shrine.
- Upgrades. The arrow next to a class buys its upgrade immediately. One player pays and the entire clan benefits. The same applies to vision modes. Thermal helps spot humans and wildlife, Electro reveals Aliens and Marine machines, and PredTech detects rival Predators and their equipment.
- Population. Each commander gets 75% of the mission's solo limit in a duo and 50% in a trio, rounded down. Pods in flight reserve space.
- Recovery. With no hunters left and none on the way, you receive 20% of the value of each trophy your allies collect until you have 300 honor. They keep the full reward.

## Controls

These are the default bindings. Reassign them in Options → Controls or press F1 during a mission. The action buttons change with your selection.

| Action | QWERTY | AZERTY |
|---|---|---|
| Pan the camera | W A S D | Z Q S D |
| Attack move, then right-click a destination | Q | A |
| Toggle role formation for the next group order | Z | W |

| Mouse and keyboard | Action |
|---|---|
| Left-click or drag | Select one unit or draw a selection box |
| Shift + left-click | Add to the selection |
| Ctrl + left-click | Select your visible units of that type |
| Ctrl + A | Select your army |
| Ctrl + 0–9 / 0–9 | Save a control group / recall it |
| Right-click | Move, attack or interact with the target |
| Shift + right-click | Queue the next order |
| P, then right-click | Patrol between the starting point and the destination |
| T | Hold position |
| U / H / N / Y | Normal / Hostile / Neutral / Defensive stance |
| R / F / G | Use the selected unit's abilities |
| O | Toggle host search for eligible Aliens or skull collection for Predators |
| X | Drop a carried object or deploy equipment |
| E / Tab | Unit catalogue / faction panel or reinforcements |
| Arrow keys or middle-mouse drag | Pan the camera |
| Mouse wheel | Zoom toward or away from the pointer |
| C / L / B | Reset the view / find your leader / jump to a battle alert |
| Right-click the minimap | Send a team request or announce a plan |
| Enter | Confirm the briefing, open chat or send a message |
| Esc | Cancel targeting, dismiss a menu or open the mission menu |
| M | Mute or restore audio |

Formation on puts heavier fighters in front and support units behind them. Faster units wait for the group. Formation off lets everyone travel at their own speed and find separate spots near the destination. Give a fresh move order after switching.

Downed units can still matter. With a Marine or Predator selected, right-click a valid downed target to finish it off. Automatic fire ignores downed units.
<details>
<summary>Optional campaign cheats and a hidden unit</summary>

In Start Campaign, press Enter, type a code and press Enter again. Codes work solo and with AI allies. In Multiplayer, the same text goes to chat. Restarting the mission clears the effects.

| Code | Effect |
|---|---|
| ICanSeeYou | Toggle map reveal. Cloaked units still need detection. |
| PerfectOrganism | Grant faction upgrades, including Predator vision modes. |
| GetAwayFromHer | Toggle one-hit kills against vulnerable targets. |
| WeylandPays | Add 10,000 credits or honor. |
| NotBadForAnAndroid | Toggle invincibility for your side. |
| YoureOneUgly | Turn enemy and neutral units, including future reinforcements, into Hazardeous for the rest of the mission. |

</details>

## Feedback

Tell me what happened. The most useful details are the build you played (Alpha 1 R7), faction, mission or map, difficulty, number of human and AI commanders, and the last order you gave. If a teammate surprised you, tell me what you expected them to do.


Few images / Vids :

The UI is reworked.
<img width="1920" height="1080" alt="download" src="https://github.com/user-attachments/assets/672ebfa7-2f0b-4fff-9411-3e306c8dbb29" />


Coop campaign from alien : 
<img width="1920" height="1080" alt="téléchargement" src="https://github.com/user-attachments/assets/a24a069b-2d3a-43b5-9bc8-591c62ec7062" />

Predator coop campaign :
<img width="1920" height="1080" alt="téléchargement (1)" src="https://github.com/user-attachments/assets/28e1d0ff-7834-4cab-9dd2-e6b763dd7f43" />


The ragdoll and dismembrement : 

<img width="448" height="210" alt="01-Grenade" src="https://github.com/user-attachments/assets/04e4f8a5-1b61-4e0c-871d-13dd9a30428b" />
<img width="416" height="248" alt="02-Warrior" src="https://github.com/user-attachments/assets/85c92882-78f7-48c1-a140-2ac15306bad0" />



Few skirmish maps :

<img width="1920" height="1080" alt="bastion" src="https://github.com/user-attachments/assets/69d2a3b1-c25f-4f72-8bf6-079f7eec3be3" />
<img width="1920" height="1080" alt="basalt" src="https://github.com/user-attachments/assets/42b89de6-718a-405f-84d7-e341ae1a802a" />
<img width="1920" height="1080" alt="suture" src="https://github.com/user-attachments/assets/d5cd9a9c-7469-49d7-b9c5-25784e41a08b" />
<img width="1920" height="1080" alt="trident" src="https://github.com/user-attachments/assets/852aea64-e941-4888-b3dd-1e56fe7d0a31" />
<img width="1920" height="1080" alt="twin-gates" src="https://github.com/user-attachments/assets/279549fc-cb72-44fa-836a-bb5c13548982" />











