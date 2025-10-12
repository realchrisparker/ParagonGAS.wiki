The project uses the free Unreal Paragon characters. Currently, the characters needed to compile/run the sample are;

- Paragon: Wukong (Two* handed Melee Weapon)
- Paragon: Countess (Two Melee Weapons)
- Paragon: Sparrow (Two-handed Range Weapon)
- Paragon: Twinblast (Motion Matching)
You will need to add these to the project in their default directories from the Epic Games Launcher.

NOTE: Animations used in the YouTube Videos (Solodev) are not included in this sample. These are paid for assets created by 9CG. Please check out their work and support this excellent creator.

- https://www.fab.com/listings/02b4b496-4591-4cee-8970-e28c08026eae
- https://www.fab.com/listings/cce2c969-b84c-4fb8-9fbc-b373d469cfec

This means there are Montages and Animation Sequences that are referenced but not included. You will need to create your own Montages from animation sequences you have, either free or licensed.

Each player character has two Animation Blueprints. The first uses the Paragon animations and blendspaces. The second uses the ones I created for the YouTube video series. Both utilize the base class PGAS_PlayerAnimInstanceBase.h, which implements thread-safe updates of variables.

To clarify, I chose to do it this way because the provided Paragon fighting animations from Epic did not fully showcase the combat system. This led me to decide to use licensed animations for the YouTube series, particularly for the concept of chaining attacks to make combos.

# Animation Errors
Upon opening the project for the first time, you will see errors due to missing elements. The majority of these can be solved by deleting the animation blueprints used for the YouTube series. These ABPs end with the number 2, such as ABP_Countess2, etc.. The normal ABP_Countess and others are the ones that use the free animations that come with the Fab characters.

# Combat Core Component
The combat core component has a TArray property called "Attack Types".
<img width="560" height="777" alt="Screenshot 2025-10-10 132521" src="https://github.com/user-attachments/assets/c12cca2a-6b3a-4033-b630-0085c70e3963" />

This property drives the combat system. It allows you to add your GAS attacks.
- Ability Tag: The gameplay tag that associates the combat attack with your GAS ability. They should be the same. The combat system will use this tag to activate your GAS ability.
- Attack Hand: Tells the system what is the dominant hand causing this attack (Left, Right, Both).
- Weapon Data: The data file associated with the weapon in the attack. Each attack can have a different weapon. Allows for situations when left hand has a sword and the right hand a gun, etc.
- Attack Type: The type of attack, such as a light attack, or a heavy, special, etc. Attacks are categorized using this property.
- Hitbox: Hitbox information. See below.
- Stamina Cost: Cost of stamina the attack will take from stamina.
- Damage Effect: The GAS effect used to calculate and inflict damage.
- Combo Index: The index in the combo chain. See below.
- Hit Stop: Determines if a successful hit from this attack causes a brief stop upon impact.
- Hit Stop Duration: How many milliseconds/seconds the hit stop affects gameplay. Default is 0.05.
- Causes Camera Shake: Determines if a successful hit causes a camera shake effect.

## Hitbox Property
<img width="474" height="140" alt="Screenshot 2025-10-10 134058" src="https://github.com/user-attachments/assets/7df8a07d-e6fb-4799-b795-03a8d22d97aa" />

Hitbox property lets you set the information used by the Hitbox component.
- Start Socket: Socket name on your weapon skeleton or character skeleton that is used for the weapon sphere trace.
- End Socket: Socket name on your weapon skeleton or character skeleton that is used for the weapon sphere trace.
- Radius: Size of the sphere trace.
- Debug Draw: Determines if the attack sphere sweep is visible on screen.
The start and end sockets create the world space for the sphere sweep. This allows you to make smaller sphere or larger sphere traces that can conform to larger or smaller weapons.

## Combo Index Property
This property is of Int value. Starting at zero and growing to the number of combos that are chained. Combos are evaluated based on the current attacks' type. For example, light attacks are changed with other light attacks. Heavy attacks are changed to other heavy attacks, and so on. The system will look for the next combo in the chain. First attack should have Combo Index value of 0, the next in the chain 1, and so on.

# Animation Montages
When creating your own Montages to be used inside of GAS Abilities, there are two (UPGAS_GameplayTagNotify) "PGAS Gameplay Tag Notify State" that you need to add for the combat system to properly work.

<img width="864" height="315" alt="Screenshot 2025-10-12 105853" src="https://github.com/user-attachments/assets/77fb7ae6-dbe7-4b09-baaf-67d98781c535" />
Set the first notify state "Notify Id" property to "Attack". This is a window notify state, so the system will process the start and end of the notify. This means you should extend it as far as necessary to accommodate the actual attack. During this window, the Hitbox is activated and hits are registered from the sweeps.
Set the second notify state "Notify Id" property to "Combo". This is a window notify state, and tells the system that the combo window is open. Extend this as wide as you need. The larger the window, the easier combos are to execute.

