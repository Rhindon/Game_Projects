# Asteroid Ambush
**Genre:** 2D arcade shooter  
**Status:** Completed / Playable  
**Engine:** Construct 2 (later revisions in Construct 3)  
**Project Type:** Free, noncommercial fan project

*A personal challenge to recreate a classic mini-game and see a development project through to completion.*

## The Premise

Inspired by *Beetle Mania* from *Super Mario RPG*, Asteroid Ambush is a playable arcade-style game built around shooting bouncing asteroids.

The goal was to recreate the original gameplay while introducing a few changes of my own, including a horizontal shockwave for clearing low-bouncing asteroids.

**[Play Asteroid Ambush on Game Jolt](https://gamejolt.com/games/AsteroidAmbush/641229)**

## Core Gameplay
- Left/Right movement of the Player Spaceship
- Vertical firing of the primary weapon to destroy falling asteroids
- Horizontal shockwave to eliminate low-bouncing asteroids (no score added)
- Score multiplier for chair reactions from destroyed asteroids
- Extended gameplay by rapidly pressing the fire button after being hit by asteroids or debris
- Recovery and shockwave +1 pick-up items

## My Contributions

- Recreated the core gameplay using Construct 3.
- Designed and implemented an original horizontal shockwave mechanic.
- Completed a playable game from start to finish.

## Development Challenges

The primary challenges involved the scoring system and how to handle the bouncing asteroids that got too low to shoot.

I solved the scoring problem by passing asteroid instance IDs and related scoring data to the debris objects created when an asteroid was destroyed. This information included score values and multipliers that could then be carried forward if the debris collided with another asteroid.

At the time that I made this game, I was still very much a novice. I didn't fully understand all the nuances of game design or the tool I used. Rather than "fighting" the system, I simply created a new mechanic. This is how the horizontal shockwave came about. I couldn't figure out how to address the asteroids that bounced too low with the way I had programmed it, so, I just added a way to wipe them out altogether!

## Lessons Learned

The biggest lesson I learned was the confidence I gained when I simply saw a project through to the end. What this means is that I have always struggled to finish what I start. The reasons why are varied and long. But now that I had a first-hand experience of finishing a project, I had a new foundation to build upon when it came to what I needed to do to make larger, more ambitious projects.

I further learned about the need for promotion, planning, and seeking help from collaborators for art and music. 

## Screenshots

![Asteroid Ambush Title Screen](images/AA-Title_Screen.png)
![Asteroid Ambush Gameplay](images/AA-Game_Play.png)

## Project Background

Asteroid Ambush was developed as a free, noncommercial fan project rather than a commercial release. Its purpose was to challenge myself to recreate an existing gameplay concept as faithfully as possible, while introducing a few original elements and proving to myself that I could finish what I started.

The result is a complete, playable fan-made project.

*Super Mario RPG and its original mini-game are the property of their respective rights holders. Asteroid Ambush is an unofficial fan project.*
