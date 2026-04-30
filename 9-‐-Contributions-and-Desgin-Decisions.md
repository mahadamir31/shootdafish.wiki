Vicente:
For this deliverable, my main contribution was the implementation of the physics-based mouse tracking mechanism for the Fish class, with drag and exponential velocity smoothing to create an intuitive movement effect on the cursor's trail. Also, I programmed rotation tracking, such that the orientation of the fish sprite is always in the same direction as its movement. I had also created the Button class that can be reused on all screens and menus of the game, with functionality including detecting hovers using the common UI helper code, handling presses, as well as support for text and sprite modes of displaying buttons.
<img width="636" height="893" alt="image" src="https://github.com/user-attachments/assets/48bcfe26-2a85-4973-bd9f-689ff20c65d5" />

Mahad:
For this deliverable, I contributed by focusing my implementation on the Fish class, where I helped tune a physics based mouse following system using drag coefficients, exponential velocity smoothing, and rotation tracking. I also implemented elliptical barrel boundary collision, which clamps the fish's position to an ellipse edge and strips outward velocity on impact. Additionally, I produced UML design documentation for the core components of the system, including conceptual class diagrams, detailed class diagrams, and sequence diagrams.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/535f845e-0b87-40e1-9b3e-1919e3af43d7" />
<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/616d2573-5f5e-46c5-b2bb-859377631627" />

Jaime:
For this final sprint I worked on a lot of different things. I primarily made all the art and assets in the game. Throughout the process though, I helped Rahem reshape the codebase, helping with main and its scene manager since that’s what he had provided the code for in the last sprint (20%). Then I helped Josh refine the gun class by adding most of the implementation for the blunderbuss logic (80%) and adding all the implementation for the gun's slight angle variation between shots and the recoil/shooting animation logic as well.
<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/b0392153-5750-4771-a4df-066ce3285515" />
<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/7aff2ac2-1fc3-46f7-bc11-4f584d9174e7" />

Rahem:
For this deliverable, my main contributions were creating a folder/file structure for others to follow and put their work in. At the beginning all elements were in one file but I (with some help from Jaime in the main.ms file, 80% me 20% him) broke them up into sensible folders. I also worked on creating persistence using the Microstudio storage API, which stores data via key, value pairs. Keys that are stored into this “database” are the player’s settings and player’s best score.
<img width="1100" height="686" alt="image" src="https://github.com/user-attachments/assets/ecf9376e-ee46-44fe-a65d-dde828a12c84" />

Josh:
For this deliverable, my main contributions were in creating the gun, guncontrolz, and projectile models. I  implemented all of the collision logic, physics, update and draw functions, chances, and all of the other various functions across the three models, with the exception of the implementation of the blunderbuss, in which me and Jaime collaborated on (80% Jaime, 20% me). I then finished by tying these models in where appropriate in the app_state and play_screen classes respectively.
