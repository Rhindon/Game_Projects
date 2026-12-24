# Sunday Driver (Working Title)

**Genre:** Open-world driving / exploration  
**Status:** Development is on hold; limited technical experimentation ongoing  
**Engine:** Construct 3  
**Project Type:** Independent game project  

![Sunday Driver temp logo](images/2026-05-04_Sunday_Driver_Logo_temp.png)
This is an AI-generated placeholder image. It is not the final art style but represents what the game could look like. All final art will be human-designed
.
## The Premise

*Sunday Driver* is an open-world driving game built around speed, exploration, and the satisfying flow of navigating a colorful, interconnected city.

The game was initially conceived when I wanted to make my own racing game but struggled with how to implement intelligent computer-controlled opponents. So I filtered out what I didn't think I *could* do and focused on what I felt more than capable of developing: *driving*. Games like *Need for Speed: Most Wanted U* (Nintendo Wii U) and *Burnout Paradise Remastered* (Nintendo Switch) fueled my engine to create a game about the blissful thrill of effortlessly flowing and weaving through traffic, dodging obstacles and other cars with deft driving skills as if your hands were on cruise control.

The project soon gained another distinctive element: city maps originally drawn by a friend's elementary school students. Their simple-but-imaginative road layouts became the foundation for a city filled with distinctive districts, long straightaways, winding streets, and plenty of opportunities for discovery — the latter of which I would add within the gaps of their map designs.

Rather than focusing on a traditional storyline or central antagonist, the game emphasizes the driving experience itself. Players are intended to navigate the city through a variety of challenges, including time trials, survival runs, escapes, and potentially delivery-based missions that give their adventures a loose narrative structure. In addition, each district will have its own unique feel and personality, with various items to find and collect and landmarks to discover.

My goal is to make driving feel exhilarating without being exhausting. With relatively simple controls and a little practice, players should discover the satisfaction of maintaining momentum, navigating obstacles, and finding their own path through a city that rewards both speed and curiosity.

## Core Gameplay

- **Master the art of driving.** Maintain speed and momentum while navigating city streets, sharp turns, hills, traffic, and environmental obstacles. Precise steering, braking, and drifting should allow skilled players to maneuver through demanding situations without constantly slowing down.

- **Explore an interconnected city.** Travel freely between distinctive districts, each featuring its own road layouts, landmarks, and opportunities for discovery. Hidden routes, shortcuts, and collectibles reward players who venture beyond the obvious path.

- **Take on varied driving challenges.** Planned game modes include:
  - **Time Attack:** Race to a destination before time or fuel runs out.
  - **Survival:** Reach a series of waypoints while managing a limited fuel supply.
  - **Escape:** Outmaneuver pursuing vehicles before running out of fuel.

- **Manage fuel and vehicle performance.** Fuel is continuously consumed, even while idling, though at a slower rate during free roaming than during active challenges. Players must plan their routes and refueling stops while balancing acceleration, steering, drifting, and braking. Discoverable fuel tanks would allow players to permanently increase fuel capacity and drive longer between gas stations. Certain missions may also introduce payloads that affect vehicle handling. Different game modes may force the player to follow defined routes with limited fueling station locations.

- **Enjoy the freedom of free roaming.** Outside active challenges, players can explore the city at their own pace, discover new routes, collect items, and become familiar with its districts.

- **Find your own driving rhythm.** The intended controls emphasize accessibility and responsiveness, allowing players to develop the skill needed to maintain a smooth, satisfying flow through increasingly demanding roads.

## Presentation & Player Experience

### Presentation  

_Sunday Driver_ is a game that I want to feel visually unique, easy to read, and vibrant. Rather than relying upon the most detailed graphics, the game will use a simplified mashup of cell-shaded graphics and pixel art. Each district of the city will have its own color palette, building design, and unique landmark(s). Instead of having a huge list of various details as many realistic driving/racing games have, the setting will use the overall vibe to set the tone.

The music will also act as a character trait for the game, with each district having at least two tracks unique to that location (one for day, one for nighttime...and with a seamless transition between the two)...with many more tracks that are discoverable through exploration. Each district type will have a specific genre (eg: the industrial district will be more grunge rock, and the park district will be more orchestral), making districts familiar but not losing their identity to that same familiarity. The sound effects have not been considered much (yet), but I am considering somewhere between 16-bit and 64-bit quality to keep with the colorful arcade feel.

### Player Experience  

The experience I deeply hope to deliver is the pure thrill of driving fast through a large, varied cityscape. While it will not be nearly as large as any of the games that have inspired this project (eg: _Burnout Paradise Remastered_ and _Need For Speed: Most Wanted U_), my hope is that the player will feel as if they're on an endless drive of pure speed. Whether taking the long, flowing roads outside the main city districts or weaving through the twists and turns therein, I want the player to feel a sense of joy and abandon in driving even before they attempt any of the game's driving missions. With exploration being a complementary but vital part of the game's features, I hope to make the player feel rewarded for the time spent simply enjoying the experience at its most basic element: driving fast.

## Design & Development

### My Contributions

- Developed the original game concept, emphasizing driving flow, accessible controls, exploration, and varied challenges.
- Designed and experimented with vehicle movement, handling, and driving mechanics using Construct 3.
- Began adapting city maps originally drawn by elementary school students into an interconnected game world.
- Planned distinctive city districts, environmental obstacles, landmarks, and opportunities for exploration.
- Developed proposed challenge modes, fuel-management mechanics, and vehicle upgrades.
- Created and organized game-design documentation using Milanote, including gameplay concepts, progression ideas, and visual references.

### Development Challenges

One of my earliest challenges was figuring out how to develop an enjoyable driving game without relying on sophisticated computer-controlled opponents. This led me to focus on the driving experience itself rather than traditional racing competition.

Another major challenge has been translating imaginative, hand-drawn city maps into environments that feel coherent, navigable, and enjoyable to explore. I've experimented with several methods of creating a semi-automated road-building system, trying to find a balance between freeform road design and manually assembled road pieces.

Recently, I discovered a third-party Construct 3 add-on that allows roads to bend and curve through mesh manipulation. This could provide the flexibility I need without requiring extensive manual adjustments to individual road segments. Early experiments have been promising, although the system is still being evaluated.

As development progresses, I'll also need to refine vehicle handling, mission pacing, environmental interactions, and the relationships between driving challenges and free exploration.

### Design Documentation

My Milanote boards document the game's proposed mechanics, challenge modes, driving controls, environmental concepts, city structure, and progression ideas. They also include visual references and notes exploring the intended presentation and player experience.

**Development note:** Some driving mechanics have undergone early implementation and experimentation, while other features remain conceptual or subject to revision. The documentation reflects the game's intended direction rather than a complete set of implemented systems.

## Lessons Learned

The art of simplicity is a deceptively complex thing. Even though I'm not seeking to make a hyper-realistic driving game, I still have to ensure that its features work well together. Ultimately, I want the gameplay to speak for itself — clearly and intuitively, without the player having to consciously think about every little detail.

I've struggled to find creative solutions to some of Construct 3's limitations. The road system is a worthy example: If I use pre-designed road tiles, I get easy-to-place pieces and greater control over the artistic details, but I'm also limited to those specific pieces. Creating enough variations and ensuring they connect seamlessly has already proven painstakingly time-consuming. Adding even more pieces would only compound the problem.

Abandoning the pre-designed tile system would give me greater flexibility in creating different road shapes, but I've struggled to make those roads connect seamlessly while maintaining a consistent width and appearance. Both approaches have presented challenges that could make building even a single district an unnecessarily tedious process. The LineRenderer add-on will hopefully be the solution to this...

Although I believe I'm keeping the project within a reasonable scope, I've also struggled to devise a series of non-racing game modes that feel exciting, varied, and provide some sense of purpose. In other words, answering the player's inevitable question: "Why am I even doing this?"

Experimenting with different missions, including a possible delivery-based mode, will help determine whether I'm onto something — or whether the design needs another trip back to the drawing board.

## Project Status & Future Plans  

### Project Status  

The game is still very much in its early stages. I've been stuck trying to find the balance between "driving feel" and implementing a viable road design system. Both will have to go hand in hand, for how the car drives will affect _and_ depend upon the road design, and vice versa. Once I have those two features locked in, I estimate that the rest of the project will be "easier" to implement. The game modes, adding hidden paths, and testing additional mechanics will be among some of the allegedly simpler components. (But that might just be my naïveté speaking.) In addition to the game's status, I have friends on "standby" willing to contribute. The holdup rests in the necessity of available funds and planning so they know what it is, exactly, that they'll be doing.

### Future Plans  

In a nutshell:
- Implement the road design system
- Refine and finalize the car driving mechanics
- Add a simple "point A to point B" gameplay feature
- Finalize a single district layout
  - Work on adding a second layout to test the tunnel that hides the transition between layouts and maintain the semblance of a larger, connected city
- Add basic scenery and landmarks
- Refine the gas system
  - Add gas stations
- Prepare scripts for voice actors, including an in-world "radio DJ"
- **Delivery Dash:** Collect and transport payloads to designated destinations while dealing with traffic, obstacles, and potential interference. (Note: this may become the more prominent gameplay mode with variation.)
  - This is a specific game mode that I am considering to add greater variety and interest to the game's driving missions.

This is definitely not a complete list, but it summarizes much of my more immediate plans.

## Screenshots & Media  

### The Game In Action
![SD Screenshot](images/2025-01-14_SD_Video_Screenshot.png)  
[YouTube Video from my channel for early Sunday Driver footage](https://www.youtube.com/watch?v=ztHmRlGLqKo)

### AI Sample of City District Layout
![Sample city layout](images/2026-12-24_Sunday_Driver_Districts_AI_sample.png)

### The Game Pillars  
![Game Pillars](images/2025-01-18_01_Game_Pillars.png)

### Samples of the Kids' Original Drawings
<img src="images/MAPS_2024-10-29_SD_Map_Montrell.jpg" width="25%" alt="Montrell's map"><img src="images/MAPS_2024-10-29_SD_Map_Anna.jpg" width="25%" alt="Anna's map"><img src="images/MAPS_2024-10-29_SD_Map_Ava.jpg" width="25%" alt="Ava's map"><img src="images/MAPS_2024-10-29_SD_Map_Edward.jpg" width="25%" alt="Edward's map">
