I created a game that is to protect the Laie Temple and your spirit. I used the created map to add six more temptations to each monster. Players need to shoot them in the game to fight the monsters and keep them away from the temple.

<img width="1027" height="600" alt="image" src="https://github.com/user-attachments/assets/f8c61cc4-5a98-47b0-98ba-85082d733762" />

<img width="1400" height="820" alt="image" src="https://github.com/user-attachments/assets/fb5d4f5d-1204-4164-87c9-a4864bb2504c" />

<img width="1028" height="642" alt="image" src="https://github.com/user-attachments/assets/f17c2787-856f-41eb-94ea-50994baccc2b" />

I turned the 3D Laie game into a zombie game that user has to use gun to defense the temple. Created an algorithm to generate satan and zombies to attack the temple. Created the native Windows zombie-defense version.

<img width="1458" height="827" alt="image" src="https://github.com/user-attachments/assets/8ba82fc1-5180-40fd-9779-b5085a78ed9a" />
<img width="1457" height="827" alt="image" src="https://github.com/user-attachments/assets/05c98846-e872-4923-b4c8-4c7fb6da6208" />


Features:
- Gun aiming, shooting, ammunition, and reloading
- Procedural zombie and Satan boss models
- Curved enemy navigation toward the temple
- Increasing wave size, health, speed, and damage
- Temple health, score, boss indicator, and game-over state
- Satan appears in wave 1 and every fourth wave
- Music, blue sky, and moving clouds retained


<img width="1458" height="822" alt="image" src="https://github.com/user-attachments/assets/0a54ea81-1088-4b57-b4c9-682e25e72026" />


Replaced the generic Satan shape with an image-guided 3D devil: extract the reference silhouette and dominant colors, build an extruded textured body, then add modeled horns, limbs, wings, and a walking cycle. I’ll also add a clear opening mission notice: protect the temple and protect your spirit. I’m searching for a reusable public-domain or openly licensed devil reference now.

Updated native zombie game:
- Monsters spawn visibly and continuously chase the player.
- Zombies use close attacks; Satan uses ranged spiritual attacks.
- Added Spiritual Power bar and damage flash.
- Added zombie shouts, Satan roar, and proximity-based nervous heartbeat.
- EXE and music playback test passed.

I found six public-domain devil references spanning a horned satyr, infernal demon engraving, flying Mephistopheles, theatrical Mephistopheles, winged Lucifer, and medieval demon. I’m extracting each silhouette and edge structure, recoloring it, and mapping it onto six separate lightweight 3D rigs.
The six conversions are now distinct 3D rigs rather than flat rectangles: paired horns and eyes are correctly spaced, limbs are animated, two types have wings, two have tails, and the sixth is a larger Temple Corrupter boss. I’m running the packaged-game checks now, including first-wave variety, player tracking, and the new opening mission warning.

Labeled the six devil types with six of the traditional seven deadly sins—Pride, Greed, Lust, Envy, Gluttony, and Wrath—so the game does not incorrectly imply Christianity recognizes only six. Each label will float above its devil and the opening mission notice will explain the mapping.
The labels are now highly visible above each moving devil, with a dark backing so they remain readable against the bright temple landscape. I’m packaging this labeled edition and rechecking the EXE, and music.

<img width="128" height="192" alt="devil_cv_1" src="https://github.com/user-attachments/assets/588436fe-b6e2-4def-9dd2-a867eb3d6fce" />
<img width="128" height="192" alt="devil_cv_2" src="https://github.com/user-attachments/assets/40305bad-7003-487c-aa8d-c1c723f27b00" />
<img width="128" height="192" alt="devil_cv_3" src="https://github.com/user-attachments/assets/e80f2342-dbcf-4b34-bec0-ecc97fb72d75" />
<img width="128" height="192" alt="devil_cv_4" src="https://github.com/user-attachments/assets/d03f19fe-2f5c-496e-95c7-26039c8d7568" />
<img width="128" height="192" alt="devil_cv_5" src="https://github.com/user-attachments/assets/c9850d04-6502-48b2-9a54-863341b68404" />
<img width="128" height="192" alt="devil_cv_6" src="https://github.com/user-attachments/assets/d5c3b799-7f6d-4d2e-b695-3c03335cd163" />

Created and validated six editable Blender 5.0 projects:
- Pride — Horned Satyr
- Greed — Infernal Beast
- Lust — Winged Reaver
- Envy — Mephisto Stalker
- Gluttony — Fallen Lucifer
- Wrath — Temple Corrupter
Each contains separate editable body parts, materials, packed CV texture, lights, camera, and scene collections.

Expanded this into six visually distinct devil types, each derived from a different openly reusable historical reference and converted into a lightweight 3D walking enemy. They’ll share the tracking AI but differ in silhouette, horns, wings/body proportions, color, speed, damage, and spiritual attack behavior.

Completed the updated game:
- Six image-guided 3D devil types with horns, wings, tails and animated walking.
- Devils continuously track and approach the player.
- Opening warning: “Protect the Temple — Protect Your Spirit.”
- Public-domain references include historical demons, Mephistopheles, and Corti’s Satan.

