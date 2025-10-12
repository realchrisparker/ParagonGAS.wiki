The project uses the free Unreal Paragon characters. Currently, the characters needed to compile/run the sample are;

- Paragon: Wukong (Two* handed Melee Weapon)
- Paragon: Countess (Two Melee Weapons)
- Paragon: Sparrow (Two-handed Range Weapon)
- Paragon: Twinblast (Motion Matching)
You will need to add these to the project in their default directories from the Epic Games Launcher.

NOTE: Animations used in the YouTube Videos (Solodev) are not included in this sample. These are paid for assets created by 9CG. Please check out their work and support this excellent creator.

https://www.fab.com/listings/02b4b496-4591-4cee-8970-e28c08026eae
https://www.fab.com/listings/cce2c969-b84c-4fb8-9fbc-b373d469cfec
This means there are Montages and Animation Sequences that are referenced but not included. You will need to create your own Montages from animation sequences you have, either free or licensed.

Each player character has two Animation Blueprints. The first uses the Paragon animations and blendspaces. The second uses the ones I created for the YouTube video series. Both utilize the base class PGAS_PlayerAnimInstanceBase.h, which implements thread-safe updates of variables.

To clarify, I chose to do it this way because the provided Paragon fighting animations from Epic did not fully showcase the combat system. This led me to decide to use licensed animations for the YouTube series, particularly for the concept of chaining attacks to make combos.