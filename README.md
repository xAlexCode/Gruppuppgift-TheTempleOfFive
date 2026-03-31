# The Temple of Five

![The Temple of Five Startpage](/public/images/startpage.png)

Welcome to **The Temple of Five**, a digital escape room and atmospheric puzzle adventure game created by **The Pogo Stick Pioneers**. 

## About the Game

In a future where cities collapsed and the jungle reclaimed the world, one structure still breathes with dormant power. The Temple of Five Elements holds ancient survival tech sealed behind trials of Wood, Fire, Earth, Metal, and Water. These are the Wu Xing, the Five Phases: not just elements, but forces in motion  growth, transformation, stability, structure, and flow. To restore balance, you must pass each chamber and retrieve the tool bound to its phase.

But the temple does not reward effort alone. It rewards timing. Move too slowly, and a mechanism misaligns. A seal cracks. An element returns imperfect. Collect the true five, complete the cycle, and the final altar will open. Fail, and the temple will send you back to the chamber that broke the balance.

Restore the balance or leave with nothing.

### **Core Features**

- **Five Elemental Trials:** Distinct puzzles for Wood, Fire, Earth, Metal, and Water.
- **Immersive Atmosphere:** Dynamic audio, custom CSS animations, and thematic visual effects.
- **Real-time Scoring:** Progress tracking with a highscore system based on speed and accuracy.
- **Full Accessibility:** Designed for both mouse and keyboard navigation (ARIA-compliant).
- **Responsive Design:** Optimized for various screen sizes, from desktop to mobile.

## My Contribution

My role in the project focused on front‑end development and interaction logic across the game. I worked both on individual chambers and the project as whole.

My contributions included:
- Developing and building the Metal chamber (logic, UI, interaction flow)
- Developing and building the Final Validation chamber, which extends the Metal chamber’s slot‑based logic
- Organizing the structure the project’s folder and architecture
- Alot of debugging and troubleshooting across multiple rooms
- Contributing to UI consistency, component behavior and interaction polish
- Supporting the team with logical flow, naming conventions and maintainable code patterns

### Metal Chamber
The Metalroom is a memory challenge inspired by Simon Says, where the player must observe and reproduce a sequence of color signals. The room introduces time pressure, increasing difficulty across three levels, and strict input control to ensure the player cannot interact until each sequence has fully played. Using keyboard navigation, the player selects colors in the correct order to progress, with mistakes tracked and immediate feedback provided. Completing all levels successfully unlocks the next chamber.
![Metal chamber](<metalchamber.jpg>)

The chamber features:
- A six‑slot selection system
- Metal inspired colors (iron, copper, gold, emerald, steel)
- Keyboard‑driven navigation for accessibility
- A highlight system that guides player focus
- Real‑time feedback and a clear fail‑and‑retry loop
- The room’s interaction design emphasizes structure and deliberate decision‑making, mirroring the Metal element’s meaning.

### Final validation chamber
The Final Room is a logic‑based placement challenge where the player must arrange the five collected artifacts from the elemental chambers in the correct order. Each artifact reflects the player’s performance in its room and can be either correct or incorrect. Using keyboard navigation, the player places the artifacts into five slots and validates the arrangement. A perfect order with all true artifacts leads to victory, while any mistake sends the player to the Game Over room to replay failed chambers.
![Final chamber](<finalchamber.jpg>)


## How to Play

1.  **Enter the Temple:** Begin your adventure in the first elemental chamber.
2.  **Solve to Advance:** Read the room's unique instructions, interact with the environment, and solve the puzzle to claim the artifact.
3.  **Master the Elements:** Progress through all five rooms, adapting to different mechanics in each.
4.  **The Final Challenge:** Complete the final trial to see your total score and escape the temple!
    ![Gameplay Demo](/public/images/welcomepage.gif)

## Technologies Used

![HTML badge](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![Sass badge](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Markdown badge](https://img.shields.io/badge/Markdown-000000?style=flat&logo=markdown&logoColor=white) ![Vite badge](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white) ![Biome](https://img.shields.io/badge/biome-%2360A5FA.svg?style=for-the-badge&logo=biome&logoColor=white)

---

## Screenshots & Validation

### Chrome Lighthouse

![Chrome Lighthouse](/dokumentation/screenshots/lighthouse.png)

### Firefox Rendering

![Firefox Rendering](/dokumentation/screenshots/firefox.png)

### W3C HTML validation results

![W3C HTML Validation](/dokumentation/screenshots/w3c.png)

### W3C CSS / SASS validation results

![W3C CSS/SASS Validation](/dokumentation/screenshots/cssw3c.png)

---

## Design & Planning

- **Logic & Flow:** [Miro Flowchart](https://miro.com/app/board/uXjVGD_af74=/?share_link_id=396365481063)
- **Visual Identity:** [Figma Mockup](https://www.figma.com/proto/OJgqdjOM1fksuh2Gh2rsAX/The-temple-of-five?node-id=4-55&p=f&t=QRSCgQpighrHxX8w-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&device-frame=0)

---

## Team Reflections

### What We Learned

- **Planning and project structure are important.** We learned that building the core systems (game engine, global functions, and LocalStorage handling) earlier would have made development smoother.

- **Team collaboration was a key part of the project.** We gained valuable experience working with GitHub using branches, pull requests, and resolving merge conflicts.

- **State management improved throughout the project.** We structured the game state using LocalStorage with clear states such as _pending_, _completed_, and _failed_.

- **Accessibility and UI feedback improved the user experience.** Keyboard navigation, focus handling, ARIA labels, and small UI details like animations and progress indicators helped make the game feel more polished.

---

### Difficulties / Challenges

- **Connecting all rooms to a shared game state was challenging**, since rooms were developed before a stable core system existed.

- **Timers, intervals, and event listeners sometimes caused bugs**, especially when rooms were re-entered. We solved this by adding cleanup logic and initialization guards.

- **Merge conflicts happened frequently early in the project**, but we improved our workflow and resolved them through teamwork.

- **Replay and reset flows required careful state handling** to avoid edge-case bugs.

## Credits

### The Team: The Pogo Stick Pioneers

| Pioneer                  | Role / Profile                                                                                                                    |
| :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **Alexander Johansson**  | [![GitHub](https://img.shields.io/badge/GitHub-AlexJCodes-181717?style=flat&logo=github)](https://github.com/AlexJCodes)          |
| **Alexandra Henriksson** | [![GitHub](https://img.shields.io/badge/GitHub-xAlexCode-181717?style=flat&logo=github)](https://github.com/xAlexCode) |
| **Emil Lychnell**        | [![GitHub](https://img.shields.io/badge/GitHub-elychnell-181717?style=flat&logo=github)](https://github.com/elychnell)            |
| **Louise Sverkström**    | [![GitHub](https://img.shields.io/badge/GitHub-LolloLicense-181717?style=flat&logo=github)](https://github.com/LolloLicense)      |
| **Minai Karlsson**       | [![GitHub](https://img.shields.io/badge/GitHub-minza--42-181717?style=flat&logo=github)](https://github.com/minza-42)             |

### Visuals

- **Images:** Generated using ChatGPT's image generator.
- **Icons:** Icons provided by [Iconify](https://iconify.design/) and [Heroicons](https://heroicons.com/). Layout and design work created in [Figma](https://www.figma.com/proto/OJgqdjOM1fksuh2Gh2rsAX/The-temple-of-five?node-id=20-467&p=f&t=QRSCgQpighrHxX8w-0&scaling=min-zoom&content-scaling=fixed&page-id=20%3A467).

### Audio & Sound Effects (via Pixabay)

| Room      | Music                                                                                                             | Sound Effects                                                                                                                                                                                                                                                                                                              |
| --------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Wood**  | _Shadowed Whispers_ – [TrenoX8](https://pixabay.com/music/mystery-shadowed-whispers-321103/)                      | Click – [arunangshubanerjee](https://pixabay.com/sound-effects/film-special-effects-cassette-recorder-stop-button-mechanical-click-sound-359987/)                                                                                                                                                                          |
| **Fire**  | _Ambient Burning Castle_ – [Sound Reality](https://pixabay.com/music/ambient-ambient-burning-castle-320841/)      | —                                                                                                                                                                                                                                                                                                                          |
| **Earth** | _Abyssal Echoes_ – [TrenoX8](https://pixabay.com/music/mystery-abyssal-echoes-dark-cinematic-suspenseful-316857/) | Click – [arunangshubanerjee](https://pixabay.com/sound-effects/film-special-effects-cassette-recorder-stop-button-mechanical-click-sound-359987/) <br> Stone Slide – [u_i15wxund59](https://pixabay.com/sound-effects/film-special-effects-stone-slide-sound-effects-322794/)                                              |
| **Metal** | _Veil of Darkness_ – [TrenoX8](https://pixabay.com/music/mystery-veil-of-darkness-321167/)                        | Click – [arunangshubanerjee](https://pixabay.com/sound-effects/film-special-effects-cassette-recorder-stop-button-mechanical-click-sound-359987/)                                                                                                                                                                          |
| **Water** | _The Cave_ – [Andrea Good](https://pixabay.com/music/ambient-the-cave-220274/)                                    | —                                                                                                                                                                                                                                                                                                                          |
| **Final** | _Cursed Forest_ – [TrenoX8](https://pixabay.com/music/mystery-cursed-forest-305207/)                              | Click – [arunangshubanerjee](https://pixabay.com/sound-effects/film-special-effects-cassette-recorder-stop-button-mechanical-click-sound-359987/) <br> _Submority Boom_ – [SUBMORITY](https://pixabay.com/users/submority-30821389/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=123876) |

---
