Steel & Sigil is a browser-based 2D pixel-art medieval fighting game centered around skill-based combat, character customization, and long-term progression.

Build your own knight, choose from a growing arsenal of weapons and magical abilities, and challenge increasingly dangerous opponents. Master the combat system through precise parries, defensive timing, devastating combos, and powerful ultimate abilities.

Beyond standard duels, face powerful kings with unique combat styles, multiple phases, and exclusive rewards. As you progress, unlock new weapons, master different magics, discover alternative magic subdivisions, and eventually challenge the Dragon King.
Features
- Skill-based combat: Blocking, parrying, posture management, guard breaks, dashing, and aerial combos.
- 14 base weapons: Each with unique movesets, strengths, weaknesses, and three weapon skills.
- 17 magics: A variety of offensive, defensive, and utility abilities.
- Magic subdivisions: Unlock alternative ways to use magic, each with unique spells and ultimates.
- Weapon and magic combinations: 238 possible weapon-magic combinations.
- Ultimate abilities: Powerful cinematic attacks that consume your entire energy bar.
- Boss encounters: Ten kings and a final boss, each with distinct abilities and combat mechanics.
- Character progression: Leveling, weapon mastery, magic mastery, and unlockable equipment.
- Customization: Weapons, armor, helmets, colors, capes, and other cosmetic rewards.
- Multiple game modes: Duels, Gauntlet, Boss Fights, and Training.
- Procedural visuals and effects: Pixel-art rendering, combat effects, animations, and cinematic sequences.

Gameplay Systems
Combat and posture
Combat rewards timing and decision-making rather than simply attacking as quickly as possible.

Posture is central to the defensive system. Blocking prevents incoming damage but gradually fills your posture bar. If it fills completely, your guard breaks, leaving you vulnerable.

Parrying allows you to reverse the pressure. A properly timed parry reduces your posture, damages your opponent's posture, and creates an opportunity to counterattack.

Other combat mechanics include:
- Ground attack strings and launchers.
- Aerial combos and double jumps.
- Attack cancels into weapon skills.
- Dashes with invulnerability frames.
- Unblockable perilous attacks.
- Energy management and powerful ultimates.
- Status effects that influence combat.
Weapons and magic
Your loadout combines a weapon and a magic, allowing you to develop different fighting styles.

Weapons determine your physical attacks and weapon skills, while magic provides three additional abilities and an ultimate.

Each weapon also influences your weapon-magic combo, creating different attacks depending on your chosen combination.
Magic subdivisions
Magic subdivisions introduce alternative interpretations of existing magics.

Rather than functioning as entirely separate magic types, subdivisions replace the spells, ultimate, and combo payload of their parent magic.

Examples include:
- Mist: An alternative Water magic focused on deception and evasiveness.
- Azure Flames: A blue-fire variation of Fire magic.
- Chains: A Metal subdivision focused on restraints and movement control.
- Prism: A Crystal subdivision built around lasers and refraction.
- Temporal: An Aether subdivision focused on manipulating time.
Subdivisions unlock through magic mastery.
Boss progression
Challenge powerful kings to obtain exclusive weapons and magics.

Each boss has unique combat mechanics, special attacks, and escalating phases. Some encounters introduce environmental hazards or transformations.

Defeating the other kings also unlocks access to the final challenge: Vharzul, the Dragon King.
Leveling and mastery
Winning fights earns experience and improves your knight.
- Increase your overall level.
- Unlock additional starting weapons and magics.
- Improve individual weapon mastery.
- Improve individual magic mastery.
- Earn exclusive mastery rewards.
- Unlock additional cosmetic equipment.
Game Modes
Mode	Description
Duel	Fight individual AI-controlled champions with different weapons and magics.
Gauntlet	Survive consecutive opponents and attempt to reach the Black Knight.
Boss Fights	Challenge powerful kings and earn exclusive rewards.
Training	Practice against a configurable training opponent.

Controls
The following are the default keyboard and mouse controls. All controls can be remapped in Settings.
Action	Default Input
Move	A / D or Arrow Keys
Jump / Double Jump	W
Crouch	S
Attack	Left Mouse Button / J
Dash	Space
Block / Parry	Shift / Right Mouse Button
Weapon Skills	Q / E / R
Magic Skills	Z / X / C
Weapon + Magic Combo	F
Ultimate	V
Pause	Esc / P
Debug Hitboxes	F2

Getting Started
Steel & Sigil is designed to run directly in a desktop web browser.
Option 1: Run directly
1. Download or clone this repository.
2. Extract the downloaded files if necessary.
3. Open index.html in Chrome, Edge, or Firefox.
4. Start playing!
No build process or dependency installation is required for normal gameplay.


GitHub Pages
Steel & Sigil can also be hosted through GitHub Pages.
1. Open your repository settings.
2. Navigate to Pages.
3. Select Deploy from a branch.
4. Select the main branch and / (root) directory.
5. Save your settings.
Technology
Steel & Sigil is built using:
- HTML5 – Application structure and browser delivery.
- CSS – Interface styling and presentation.
- JavaScript (ES6+) – Combat systems, game logic, AI, progression, and rendering.
- Canvas – Pixel-art rendering and game visuals.
- LocalStorage – Persistent player settings and progression.
- Node.js – Headless gameplay testing and development tools.
- Playwright – Automated browser testing.
The project uses a modular architecture, separating combat, weapons, magic, characters, bosses, effects, UI, and progression into individual systems.
Project Structure
SteelAndSigil/
├── index.html
├── src/
│   ├── art/           # Character and weapon artwork
│   ├── bosses/        # Boss AI, phases, and transformations
│   ├── characters/    # Player, champions, and AI
│   ├── combat/        # Combat, posture, and abilities
│   ├── config/        # Game and combat configuration
│   ├── core/          # Engine, input, audio, progression
│   ├── effects/       # Particles and cinematic effects
│   ├── environment/   # Arenas and environments
│   ├── magic/         # Magic types and subdivisions
│   ├── scenes/        # Game scenes and menus
│   ├── ui/            # HUD and interface
│   └── weapons/       # Weapon definitions
├── tests/
│   ├── node/          # Headless gameplay tests
│   └── browser/       # Browser automation tests
├── tools/             # Development and balancing tools
├── docs/
│   └── screenshots/  # Game screenshots
├── CHANGELOG.md
└── package.json


Development Status
Active development
Current version: 0.12.3

Steel & Sigil is an actively developed project. Gameplay systems, combat balancing, new content, and quality-of-life improvements may continue to evolve.

For a detailed breakdown of changes between releases, see CHANGELOG.md.
License
This project is licensed under the MIT License. See LICENSE for details.
