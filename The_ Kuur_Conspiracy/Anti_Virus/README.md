# Anti_Virus

**Genre:** Fast-paced action shooter with nonlinear, Metroidvania-inspired exploration  
**Status:** Conceptual design / early technical experimentation; no representative playable prototype yet  
**Part of:** The Kuur Conspiracy  
**Engine:** Currently slated for development using *Construct 3*, but Unreal/Unity may become my resource of choice as my skills grow in those engines by the time development for this project begins

## The Premise
Deep inside a compromised computer system, the last surviving anti-virus program — the Hunter File, or File — must fight back against a multiplying infection before the system is lost. What begins as a digital battle for survival also connects to events in the wider Kuur Conspiracy universe.

The game combines frantic combat with the freedom to explore a sprawling computer-inspired world, uncover surviving information, and recover the capabilities needed to confront the source of the infection. From the beginning, the Hunter File can travel outward from a massive central hub into at least eight planned computer regions, with additional regions possible as the design develops.

## Core Gameplay
- **Fight a multiplying, spreading threat.** Enemy viruses attack, replicate, and increase pressure across interconnected computer regions. Dealing with an infestation in one area doesn't necessarily stop problems developing elsewhere.
- **Explore almost anywhere from the start.** Most computer regions are intended to be reachable early, letting players choose their own exploration path. Certain routes or rooms remain inaccessible until the player finds another way in, acquires an upgrade, or returns with new knowledge. Exploration is a major part of the experience, not just a break between battles.
- **Balance urgency against discovery.** Clearing enemy concentrations creates opportunities to investigate, but spending too long exploring can leave other areas vulnerable. Periods of relative calm are intended to give way to renewed threats.
- **Upgrade the Hunter File.** Collect binary-inspired bits and assemble bytes to improve abilities and combat stats. Suggested starting configurations offer different emphases on offensive, defensive, and balanced capabilities, with options for greater player customization.
- **Adapt to changing conditions.** A proposed *computer cycle system* introduces timed changes to enemy behavior and region-specific environmental hazards, encouraging players to reassess their approach.
- **Challenge the final boss immediately — or prepare first.** **Challenge the final boss immediately — or prepare first.** The Hunter File begins in a massive central HUB, home to the final boss. Players can challenge it immediately, but at a severe disadvantage. As the boss grows stronger over time, exploring other regions provides recovery opportunities and upgrades to help close the power gap. Routes to these regions are relatively safe, allowing players to explore without confronting the boss first.

Limited stealth and environmental puzzles support the exploration: some encounters are better avoided, while secrets, shortcuts, and system access may depend on observation and navigation rather than combat alone.

## Presentation and Player Experience
The computer is envisioned as a large, interconnected world, organized around the central HUB and at least eight planned regions inspired by computer hardware and system functions, such as processing, memory, storage, cooling, and power. More regions may be added when justified by the design. Players can choose their own route through much of this world early on; some areas require returning later to explore previously inaccessible passages. Each region is intended to introduce its own hazards, opportunities, and effects on the larger infection.

The proposed camera sits behind and above File, evolving from the project’s earlier strictly top-down, two-dimensional control and presentation concepts. It aims to emphasize the battlefield while preserving a dramatic sense of speed. Controlled camera lag is intended to heighten the energy of quick turns and strafing without making slower exploration feel awkward.

A stylized digital visual language and energetic electronic music support the game's changing pace: high-pressure swarm combat contrasted with tense periods of exploration and discovery.

For the game feel, I want to give the player the sense that the conditions of the computer system are all dependent upon their actions. They get to assess the situation in part and in whole, deciding which areas and which situations take priority (incidentally, conducting actual computer troubleshooting steps in the process! I'm basically making IT professionals by training them in a video game). Can they afford to risk a growing virus threat level in the Cooling Fan sector to go find a necessary upgrade in the CPU area? That's for the player to decide. But no matter what they do, they'll feel that tension and ebb and flow of intense action and calm exploration.

## Design & Development

### My Contributions

_(All proposed features are in conceptual stages presently.)_

- Developed the original game concept, including the Hunter File protagonist, central infection threat, and computer-inspired setting.
- Designed proposed gameplay system involving virus replication, regional threat management, exploration, combat, and upgrades.
- Developed the concept of an interconnected computer world where the player's decisions influence conditions across multiple regions.
- Planned nonlinear progression, including opportunities to challenge the final boss early or explore other regions to improve the player's chances. Players can explore virtually any area of the computer from the start and in any order. (This further takes minor influence from the Mega Man franchise, where defeating one boss (and acquiring their power) will affect other levels and/or will grant an advantage over other bosses.
- Created design documentation exploring enemy behaviors, weapons, system maps, interface concepts, and progression mechanics.
- Experimented with early technical implementations, although no representative playable prototype has been completed.
- Personally created the original design sketches, system maps, interface mockups, and other visual documentation using pencil and paper or MS Paint.

### Design Documentation
The supporting materials include handwritten gameplay-loop sketches, system maps, interface mockups, enemy behavior specifications, weapon concepts, and proposed progression and encounter systems. They explore questions such as:
- How rapidly growing enemy populations should create pressure across different regions
- How player exploration and file recovery can affect progression toward the final encounter
- How distinct enemy roles and region-specific hazards can change combat decisions
- How bits, bytes, upgrades, and optional starting configurations could support different play styles
- How timed computer cycles could vary otherwise familiar locations
- How a dramatic camera perspective can remain readable during dense combat

**Development note:** This README describes the intended design, not a finished or validated set of game systems. Earlier technical experiments exist, but many documented mechanics, numerical values, maps, and interface designs remain proposals subject to prototyping and revision.

## Lessons Learned

**Game Design:** Early in my game-development journey, as a naïve, wide-eyed, and hopeful game maker, I developed a philosophy that game features should involve some kind of give and take (not all the time, of course). Boost your strength? Your speed gets nerfed. Your gun fires in multiple directions? Expect a limited magazine and frequent reloading. Acquired the ultimate armor? Congratulations! You're invincible. No strings attached.

That philosophy remains a foundation for much of *Anti_Virus*. I suspect the biggest lessons are still ahead of me, particularly when it comes to balancing intense action with exploration. The concept sounds promising, but determining how frequently the game should shift between these extremes — and how dramatic those shifts should be — will require actual gameplay testing.

**Systems Design:** In theory, combining fast-paced combat, exploration, region-specific hazards, an immediately accessible final boss, and interconnected computer-inspired systems should work. But I won't know how well these ideas complement one another until I begin implementing and testing them. The challenge will be finding a balance that makes the game fun and challenging without feeling impossible or unfair.

**Creative Development:** One lesson I'm beginning to appreciate is that I don't need to be completely faithful to how real computer components function. That might seem obvious, but I sometimes struggle to balance creativity with authenticity. The computer-inspired environments and systems should feel recognizable without being restricted by their real-world counterparts.

I decided to make the virus threat behave like an actual virus because, in my experience, relatively few games allow previously cleared areas to become threatened again through ongoing enemy activity. Many games treat an area as permanently cleared once the player defeats its enemies, unless they deliberately replay it. I wanted something different: a world that remains active and vulnerable even when the player is somewhere else.

**Technical Development:** An earlier shoot-'em-up (SHMUP) project taught me that simply having enemies to shoot and obstacles to avoid doesn't automatically create an enjoyable or balanced game. Translating *Anti_Virus* into a satisfying gameplay experience will require more than getting its individual mechanics to function — they'll also need to work together in ways that feel rewarding to the player.

## Project Status & Future Plans

*Anti_Virus* remains in conceptual development, with extensive gameplay ideas, original design sketches, maps, and interface concepts. I've conducted some preliminary technical experimentation, but I haven't yet developed a playable prototype that adequately demonstrates the intended gameplay.

My next priorities include:

- **Refining the project's scope:** Identifying the essential gameplay features and determining which systems should be developed first.
- **Developing a playable prototype:** Establishing the Hunter File's movement, combat mechanics, enemy behaviors, and basic environmental interactions.
- **Testing the infection system:** Exploring how viruses replicate, spread, and influence regions beyond the player's immediate location.
- **Experimenting with regional interactions:** Determining how individual computer regions, environmental hazards, and player decisions can influence the larger system.
- **Balancing action and exploration:** Testing how combat intensity, exploration opportunities, upgrades, and the growing infection threat affect the overall gameplay experience.
- **Refining the game's presentation:** Experimenting with the proposed camera perspective, visual effects, and the distinct identities of the computer-inspired environments.

Ultimately, I want *Anti_Virus* to be more than a fast-paced shooter with a computer-themed setting. I want to create an interconnected world that responds meaningfully to the player's decisions, where every victory, setback, and discovery contributes to the condition of the system as a whole.

## Screenshots and Media

![Anti_Virus Game Pilars](images/2021-12-27_01_Anti_Virus_Game_Pillars.jpg)
![Anti_Virus Enemy Population](images/2022-02-25_01_Anti_Virus_Virus_Pop_By_Area.jpg)

## Additional Context

### Connection to The Kuur Conspiracy
Anti_Virus is designed as a standalone experience connected to the broader events of Mr Spy and F.I.N.N. The games reveal different perspectives on a fixed underlying continuity: playing one title does not change another title's story events or saved progress. Their connections add meaning for players who experience more than one adventure without making any single game a prerequisite.
