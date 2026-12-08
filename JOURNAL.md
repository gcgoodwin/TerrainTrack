---
title: "TerrainTrack"
github: "https://github.com/gcgoodwin/TerrainTrack"
description: "TerrainTrack is my project for an autonomous vehicle with obstacle aware tracking capabilities. This vehicle will aim to achieve this by mounting a camera and a LIDAR distance sensor on a modified remote control car that can drive autonomously. In this way, the vehicle will rely on this 3D scan of its surroundings to autonomously traverse through uneven terrain so that it can track and follow targets. I am building this because most simple robots with tracking capabilities can track a person/ moving object, but they don't necessarily understand whether the ground between them and that person is actually traversable. For example, someone walking down a sidewalk and stepping onto the road through a driveway ramp. A basic following robot might simply drive toward them, encounter a curb, and get stuck and get damaged. TerrainTrack aims to solve this problem by creating a #D scan of its surroundings so that it can plot courses that are terrain aware."
created_at: "2026-11-26"
total_time: "10h 30m"
---

# November 25, 2026: Initial RC Car Inspection and Steering Problem
<!-- fabricate:entry 3929 -->

Today, I got the idea of building a terrain aware autonomous vehicle by creating a 3D Scan. I found that most cars now on a budget that have tracking abilities are completely blind to its nearby terrain. Similar to a Tesla car, I aimed to design a cheap way for a car to track and follow moving objects while being aware of its terrain. or example, someone walking down a sidewalk and stepping onto the road through a driveway ramp. A basic following robot might simply drive toward them, encounter a curb, and get stuck and get damaged. Initially, I was thinking mounting everything a custom drone but I realized that with the lost cost budget I am going for, it would be impractical because of the issues with power, PID ... etc. Therefore I decided that a good platform for this would be a RC car that could be modified to drive autonomously. 
When I started inspecting the RC car I realized that the RC car had a steering issue in that the wheels were stuck in the left position and was completely unresponsive to the transmitter. 
At first I thought it might be a transmitter issue but I found that the car is able to drive forward so I took a few hours to completely dissect the car and find the root of the problem. Eventually I found that that a servo was responsible for this problem. I found that it was made up a motor and a potentiometer in which the motor was worn and broken. Debugging this took quite awhile but the solution was just a simple motor replacement and re soldering.


![](https://fabricate.hackclub-assets.com/3cd0b0b559e58908c17b5c550d1d0ff8401924ad2323f016b9ebf4615e33a1ea/image-jpeg/original_rc_control_pcb.jpg)
![](https://fabricate.hackclub-assets.com/cf17d1b0b3b98620d8f06c4d426c7739a4aec445692c3f7ad60c2bfa61e807d6/image-jpeg/steering_geartrain.jpg)
![](https://fabricate.hackclub-assets.com/8cc205c3d845c979ca161422fd3cbacfa8e9ca73848765c699332a9cd49a4677/image-jpeg/steering_feedback_sensor.jpg)
![](https://fabricate.hackclub-assets.com/227080b3c82bc013a72df0c7b7295379a5e29a856efcba9ee0f727ba8f2dd3a8/image-jpeg/steering_connector.jpg)

**Total time spent: 3h**

# November 25, 2026 (entry 2): CAD the RC Chassis
<!-- fabricate:entry 3930 -->

Once I found the problem with the RC Car, I started looking at how I could mount sensors on top of it. Before I could do this, I decided that it would be best and most appropriate for me to CAD the RC car on Fusion 360 before I designed the actual mount so that I could simulate the exact dimensions before I printed the mount. I started by taking dimensions of the car including the length, width and wheel diameters. I started with the overall shape of the chassis and the wheels. I then moved to the individual components such as the axles and suspensions that connect the wheels to the base. The steering mechanism was by far the most challenging part to CAD because of the pivot alignment issues I had with the servo. After doing the battery compartment, I decided to roughly design a mold for the PCB control board. Most importantly, I created a CAD of the car so that I could save the exact width and length of the chassis so that I can design a mount that can be custom fit to the chassis.



![](https://fabricate.hackclub-assets.com/a8a343b2d978b877b157907ef9be48c33d2672d6abbdc584ba6b224ed23a96c7/image-png/Screenshot%202026-11-25%20at%2010.06.18%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/ea6d648abcabbfb7ada08bf4d9e05dc92b7cc2f4a9f8e89b584495a1d470fc88/image-png/Screenshot%202026-11-25%20at%2010.05.52%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/8fc943fd3ebffcf53ca81e9774e5a0e0e87fbfd06a44ae20b1ef8fbdb0507038/image-png/Screenshot%202026-11-25%20at%2010.06.09%E2%80%AFPM.png)

**Total time spent: 3h 30m**

# November 25, 2026 (entry 3): Designing the sensor gimble
<!-- fabricate:entry 3931 -->

Today, I designed the actual mount for the components on top of the RC car. Using the engineering design process, I decided that I needed to figure out what exact capabilities I wanted the car to perform. To do this I finalized what exact sensors I was going to use to create a 3D scan. I found the cheapest way to do this is to use a camera combined with a LIDAR distance sensor. I learned how a LIDAR sensor shoots NIR light thousands of times a second to formulate a map millions of dots around itself to find out what the topography of the ground around itself is. I decided that an effective range for this sensor should be up to 20 meters. I found that the field of view of my LIDAR sensor is going to be less then 2 degrees meaning that at 2 meters the width of my stationary scan would be about 7 cm meaning that if I wanted to create a full 3d scan of the surroundings and constantly update it, I realized that I would need a radar style gimble for both the camera and Lidar sensors. To do this I decided that I should try to experiment with a 2 axis camera gimble using 2 MG90S servos. These servos only have a 180deg FOV because I figured that a car wouldn't really need to look behind itself. Once I finalized all of the sensors that I wanted to use and acquired the EXACT dimensions so I designed a custom structure that could gimble both sensors using the 2 servos that can be secured on the car. I wanted this mount to be removable so I designeded it so that there would be 2 permanent female screw connections glued to both edges of the car and the main structure could be screw onto it and therefore be removable. 
![](https://fabricate.hackclub-assets.com/93308d2c6210987d6f7a01a6c7b1ba97aaab77c2533e469ca9bc835405e267f7/image-png/Screenshot%202026-11-25%20at%2010.23.23%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/8ac473969403796f98efcef9403781577c06c27bc50b3963d697add23d522aac/image-png/Screenshot%202026-11-25%20at%2010.35.39%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/d9c94a9a0f4fb3e9f70a08ca3f99307eccf2137940b9923c86aab473e0be0848/image-png/Screenshot%202026-11-25%20at%2010.38.46%E2%80%AFAM.png)

**Total time spent: 4h**
---
title: "TerrainTrack"
github: "https://github.com/gcgoodwin/TerrainTrack"
description: "TerrainTrack is my project for an autonomous vehicle with obstacle aware tracking capabilities. This vehicle will aim to achieve this by mounting a camera and a LIDAR distance sensor on a modified remote control car that can drive autonomously. In this way, the vehicle will rely on this 3D scan of its surroundings to autonomously traverse through uneven terrain so that it can track and follow targets. I am building this because most simple robots with tracking capabilities can track a person/ moving object, but they don't necessarily understand whether the ground between them and that person is actually traversable. For example, someone walking down a sidewalk and stepping onto the road through a driveway ramp. A basic following robot might simply drive toward them, encounter a curb, and get stuck and get damaged. TerrainTrack aims to solve this problem by creating a #D scan of its surroundings so that it can plot courses that are terrain aware."
created_at: "2026-11-26"
total_time: "14h"
---

# November 25, 2026: Initial RC Car Inspection and Steering Problem
<!-- fabricate:entry 3929 -->

Today, I got the idea of building a terrain aware autonomous vehicle by creating a 3D Scan. I found that most cars now on a budget that have tracking abilities are completely blind to its nearby terrain. Similar to a Tesla car, I aimed to design a cheap way for a car to track and follow moving objects while being aware of its terrain. or example, someone walking down a sidewalk and stepping onto the road through a driveway ramp. A basic following robot might simply drive toward them, encounter a curb, and get stuck and get damaged. Initially, I was thinking mounting everything a custom drone but I realized that with the lost cost budget I am going for, it would be impractical because of the issues with power, PID ... etc. Therefore I decided that a good platform for this would be a RC car that could be modified to drive autonomously. 
When I started inspecting the RC car I realized that the RC car had a steering issue in that the wheels were stuck in the left position and was completely unresponsive to the transmitter. 
At first I thought it might be a transmitter issue but I found that the car is able to drive forward so I took a few hours to completely dissect the car and find the root of the problem. Eventually I found that that a servo was responsible for this problem. I found that it was made up a motor and a potentiometer in which the motor was worn and broken. Debugging this took quite awhile but the solution was just a simple motor replacement and re soldering.


![](https://fabricate.hackclub-assets.com/3cd0b0b559e58908c17b5c550d1d0ff8401924ad2323f016b9ebf4615e33a1ea/image-jpeg/original_rc_control_pcb.jpg)
![](https://fabricate.hackclub-assets.com/cf17d1b0b3b98620d8f06c4d426c7739a4aec445692c3f7ad60c2bfa61e807d6/image-jpeg/steering_geartrain.jpg)
![](https://fabricate.hackclub-assets.com/8cc205c3d845c979ca161422fd3cbacfa8e9ca73848765c699332a9cd49a4677/image-jpeg/steering_feedback_sensor.jpg)
![](https://fabricate.hackclub-assets.com/227080b3c82bc013a72df0c7b7295379a5e29a856efcba9ee0f727ba8f2dd3a8/image-jpeg/steering_connector.jpg)

**Total time spent: 3h**

# November 25, 2026 (entry 2): CAD the RC Chassis
<!-- fabricate:entry 3930 -->

Once I found the problem with the RC Car, I started looking at how I could mount sensors on top of it. Before I could do this, I decided that it would be best and most appropriate for me to CAD the RC car on Fusion 360 before I designed the actual mount so that I could simulate the exact dimensions before I printed the mount. I started by taking dimensions of the car including the length, width and wheel diameters. I started with the overall shape of the chassis and the wheels. I then moved to the individual components such as the axles and suspensions that connect the wheels to the base. The steering mechanism was by far the most challenging part to CAD because of the pivot alignment issues I had with the servo. After doing the battery compartment, I decided to roughly design a mold for the PCB control board. Most importantly, I created a CAD of the car so that I could save the exact width and length of the chassis so that I can design a mount that can be custom fit to the chassis.



![](https://fabricate.hackclub-assets.com/a8a343b2d978b877b157907ef9be48c33d2672d6abbdc584ba6b224ed23a96c7/image-png/Screenshot%202026-11-25%20at%2010.06.18%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/ea6d648abcabbfb7ada08bf4d9e05dc92b7cc2f4a9f8e89b584495a1d470fc88/image-png/Screenshot%202026-11-25%20at%2010.05.52%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/8fc943fd3ebffcf53ca81e9774e5a0e0e87fbfd06a44ae20b1ef8fbdb0507038/image-png/Screenshot%202026-11-25%20at%2010.06.09%E2%80%AFPM.png)

**Total time spent: 3h 30m**

# November 25, 2026 (entry 3): Designing the sensor gimble
<!-- fabricate:entry 3931 -->

Today, I designed the actual mount for the components on top of the RC car. Using the engineering design process, I decided that I needed to figure out what exact capabilities I wanted the car to perform. To do this I finalized what exact sensors I was going to use to create a 3D scan. I found the cheapest way to do this is to use a camera combined with a LIDAR distance sensor. I learned how a LIDAR sensor shoots NIR light thousands of times a second to formulate a map millions of dots around itself to find out what the topography of the ground around itself is. I decided that an effective range for this sensor should be up to 20 meters. I found that the field of view of my LIDAR sensor is going to be less then 2 degrees meaning that at 2 meters the width of my stationary scan would be about 7 cm meaning that if I wanted to create a full 3d scan of the surroundings and constantly update it, I realized that I would need a radar style gimble for both the camera and Lidar sensors. To do this I decided that I should try to experiment with a 2 axis camera gimble using 2 MG90S servos. These servos only have a 180deg FOV because I figured that a car wouldn't really need to look behind itself. Once I finalized all of the sensors that I wanted to use and acquired the EXACT dimensions so I designed a custom structure that could gimble both sensors using the 2 servos that can be secured on the car. I wanted this mount to be removable so I designeded it so that there would be 2 permanent female screw connections glued to both edges of the car and the main structure could be screw onto it and therefore be removable. 
![](https://fabricate.hackclub-assets.com/93308d2c6210987d6f7a01a6c7b1ba97aaab77c2533e469ca9bc835405e267f7/image-png/Screenshot%202026-11-25%20at%2010.23.23%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/8ac473969403796f98efcef9403781577c06c27bc50b3963d697add23d522aac/image-png/Screenshot%202026-11-25%20at%2010.35.39%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/d9c94a9a0f4fb3e9f70a08ca3f99307eccf2137940b9923c86aab473e0be0848/image-png/Screenshot%202026-11-25%20at%2010.38.46%E2%80%AFAM.png)

**Total time spent: 4h**

# December 5, 2026: Correcting RC Car Mounting Legs
<!-- fabricate:entry 4838 -->

After finishing the initial CAD for TerrainTrack, one of the biggest problems I faced was figuring how exactly to fit or glue on the chassis. In my first CAD, I had the the 2 legs supporting the gimble mount to be roughly symmetrical, clipping both sides of the chassis. However, upon closer inspection of car, I found that the topography of the chassis was nowhere near symmetrical. After some time, I decided that on leg could be glued into the crevasse between the edge and the motor casing on the right side, and that the 2nd leg could be mounted near the middle of the chassis because it was the only place that was flat. I wanted to have the motor legs either fit snug into existing crevasses in the topography of the RC car or onto flat surfaces so that the legs could be superglued to the chassis and the gimble mount could be removable form the legs using crews and nuts that were to be designed. 

For the motor side leg, I measure the crevasse to be about 10 mm deep and 3mm wide, so with the tolerance of my 3D printer being about 0.2 mm, I designed the leg to fit tightly so that it can be glued in. I found that since both legs are mounted a different heights on the RC car, I had both legs be different legs and rise to the exact same height so that the gimble could set level to the surface. This motor side leg is 46mm tall and is about 26mm long and 3mm wide to fit into the crevasse (very thin and a concern for snapping).

For the middle leg, I had it be 31,5mm tall to rise to the same height as the motor side leg. This leg was much thicker then the motor side leg and was meant to be glued to the flat surface on top of the chassis resembling a block. For both legs I cut out lock nut insertions roughly the size of the nuts and screws I wanted to design later.

![](https://fabricate.hackclub-assets.com/d8cc3f4aaaedbf66a8966cfe2a676560a0a4f0c04f2b056655c18eb0dd19c07e/image-png/Screenshot%202026-12-05%20at%206.19.59%E2%80%AFPM.png)

![](https://fabricate.hackclub-assets.com/d4006e6f6a687886a37b59ca3dce513e8b16a6d4255c96eb3d0ed28dc564512c/image-png/Screenshot%202026-12-05%20at%206.20.13%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/46fc2a2c43d2a7ac65e896c3f853fe6e9b5fee4fa21e641237fdb19f26eebe84/image-png/Screenshot%202026-12-05%20at%206.20.31%E2%80%AFPM.png)

**Total time spent: 2h**

# December 5, 2026 (entry 2): Designing the screws and nuts
<!-- fabricate:entry 4840 -->

Once I perfected the legs to match the topography of the chassis of the RC Car, I moved to modeling the 2 nuts and screws that would help secure the deck to the mounting legs while also making it easily removable. Since I had already created an insert within my motor legs for the lock nut, I could go off those hexagonal dimensions to create the lock nut. I purposely had the insert for the lock so that the lock nut could basically stay in there forever and only the screw needed to be removed to remove the deck, making the parts harder to lose. For the nut, I had the width to be 5.42mm across the flats of the hexagon while the width across corners was 6.26mm. The internal thread diameter was 3mm and thread pitch was 0.8mm. 

As for designing the screw, I had the overall length including the head to 10.98mm and the thread pitch to match that of the nut at 0.8mm and thread diameter of 3mm. To design the actual threads of the screw (The most important part), I used Fusion's Thread feature to add threads to a cylindrical shaft of the screw and the inner hole of the nut. One concern I had was whether the small thread geometry would print accurately enough for the screw and nut to engage, since the tolerances of FDM printing could cause the threads to bind. After the dimensions, I finalized it into an stl file in which I began printing the parts.

![](https://fabricate.hackclub-assets.com/1d4553242e0de5b95b40e89feba525de4ef9acfaf96e3409018b1ad60d32e89f/image-png/Screenshot%202026-12-05%20at%206.38.23%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/c614eb695082b6dfb8c249bb3f8499e21e3796b5de4af4837e1ecd29206b5c4a/image-png/Screenshot%202026-12-05%20at%206.38.08%E2%80%AFPM.png)

**Total time spent: 1h 30m**

