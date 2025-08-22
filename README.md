# EvadeInvasion - Tower Defense Game

A tower defense game built in **Unreal Engine 5** where the player can run around, build turrets, and defend against waves of enemies.  

**Current state: Demo, only tutorial**

I was inspired to making the game like PvE league of legends and BTD6 where there are lanes with towers you must defend while having to survive yourself.

## 📂 Project Info

- **Engine:** Unreal Engine 5.1 - 3D Game
- **Language:** C++ Blueprints   
- **Platform:** PC (Windows)  

---

## Gameplay Overview

- Enemies spawn and follow a pathway toward your towers.  
- The player can move freely around the map.  
- Players interact with floor plates to build turrets via a UI menu:  
  - 🟦 **Machine Gun Turret** – fast fire rate.  
  - 🔴 **Homing Rocket Turret** – slower, but deals splash damage.  
- Turrets can be upgraded through UI menus:  
  - Range  
  - Damage  
  - Fire Rate  
- Turrets can be sold to regain money and be set to a specific targetting (first, last, close, strong/highest hp)


https://github.com/user-attachments/assets/35e4c331-b54c-4f0f-ae30-57fcddb8ea19

https://github.com/user-attachments/assets/c1981f22-21a0-41a2-9e96-7aedcbfe0221

---

## Enemy AI
- Enemies use AI to track the nearest tower as their primary target.  
- If a player is nearby, enemies will chase the player instead. Damage upon collision.
- Enemies drop money that is displayed in the top-left UI.  

https://github.com/user-attachments/assets/190b3687-0a9e-4473-beb4-36221edb663f

---

## **Skills Learned**
1. UE5 C++ blueprint usage and learning how to navigate the engine with countless features
2. UE5's 3D modeling with textures, pivot points/attachments, rotations (gun spinning), and collision/interactions to other meshes
and implementation of classes into models (parent class turret base, child - machine gun, rocket turret)
3. Object & memory allocation/management with meshes, controllers, and directors

Note: As my 2nd game demo that I've attempted, I was able to keep in mind mistakes from my 2D pygame project with a cleaner organization of files and classes. However,
it was still very messy with meshes, controllers, and blueprints still kinda all over the place. It was very fun designing the turrets and learning 3D model creation and 
learning all the UE5 tools and specific functions. But the project became more stagnent, where I mainly had to focused on just learning the engine. I most likely won't work on this more as majority of the time spent is learning UE5 specifics that became less tailored to my interest as a dev.

**Takeaways: ** 
1. Unreal engine 5 was a major learning curve compared to my first game (Spacer rogue-like in python & pygame) as going into a fully featured engine with 3D models.
2. I learned/implemented a lot of event based functions and was focused as a learning based project to experience being a game developer.
3. I had a lot of fun with this and learning the capabilities of this insane tool of UE5, I probably only have learned 5-10% of its features.

---

## Download & Installation
```- just download it ```

---
