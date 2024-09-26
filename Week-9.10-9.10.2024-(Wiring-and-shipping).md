So its been a couple of weeks since my last update. Many hardships in the stability of the PCBs, solder not doing solder things and copper pads coming straight off. These issues have been remedied for the time being though I suspect It's not the last that we'll see of them. However the project has finally arrived to Dubai with little damage to some connections, alas everything can be fixed with a little solder and flux. So a quick rundown of the past couple of weeks would be:
* Testing of mounted PCBs
* Screen mounting and testing
* beginning the involvement of ROS

***
# PCB further testing
So I've arrived at the point that perhaps the quality of PCBs produced were not all that great which is causing many issues with connections between the various channels and the multiplexers, which in turn produces inaccurate data. However annoying It is fixable but I fear that when moving the enclosure more copper pads would be damaged.

***
Following are some testing clips of the code providing an 8x8 array running.
***
![WhatsApp Image 2024-09-10 at 00 21 55](https://github.com/user-attachments/assets/7a903bbb-0ff5-4f78-8cb2-078f36c48c28)

https://github.com/user-attachments/assets/300f8bc0-8386-42a3-bed5-ebfea61ff599


https://github.com/user-attachments/assets/a3ebb298-a03e-46de-99f5-e7678fc19805

***
This clearly shows that this idea works and detects the pieces correctly. 
***
New PCB Holders were designed to eliminate bending the PCBs and allow some movement for proper adjustment.
***
![PCBholder1](https://github.com/user-attachments/assets/aa9910de-cceb-4ce8-aff7-5810a3512f97)

![PCBHOLDER2](https://github.com/user-attachments/assets/46e3671f-ef51-498c-b692-e7ce1e69c407)

# Enclosure update
Slight modification ive removed all the added supports clipped to the top of the sides and decided to fix and support their fit since the manufacturer messed up the dimensions. Holes were widened, moved and drilled for us to arrive at the following:
***
![WhatsApp Image 2024-09-10 at 00 21 53](https://github.com/user-attachments/assets/99eea630-3229-457f-a2c8-53482fa62f20)
![WhatsApp Image 2024-09-10 at 00 21 53 (1)](https://github.com/user-attachments/assets/c90af83f-d072-4f91-be86-fbcc23dab9cb)
![WhatsApp Image 2024-09-10 at 00 21 54](https://github.com/user-attachments/assets/f8350eac-8771-49b9-86d9-30a4f4e1d1c8)
*** 
I've also added plastic feet for the enclosure
***
![WhatsApp Image 2024-09-10 at 00 21 37](https://github.com/user-attachments/assets/48f7f365-1c7e-488d-bc80-5a344efee40e)
***
The top panel this way is very stable and the structure overall is very strong. However i had to decrease the height of the gantry supports by 3mm to allow for extra clearance for the PCBs.
***
# Wiring
looping cables around this thing is no easy task as none of them can coexist in the same plane as the gantry as to not interfere with the movement of the end effector. So i came up with an idea of having cable organizers (that i designed) attached to the top panel and path the cables to their respective positions.
***
![WhatsApp Image 2024-09-10 at 00 21 55](https://github.com/user-attachments/assets/2ba1c2b3-6196-475d-9ae6-ee7e090d24a3)
![WhatsApp Image 2024-09-10 at 00 21 57](https://github.com/user-attachments/assets/96da2fae-4cb1-4e95-bfbe-be3e1d9b7675)
![WhatsApp Image 2024-09-10 at 00 21 39](https://github.com/user-attachments/assets/e6b7ae9f-98ce-4a46-b5e6-9e3bc32355f1)
![WhatsApp Image 2024-09-10 at 00 21 57 (1)](https://github.com/user-attachments/assets/c0df5af6-e413-4f5f-b73f-6ad96a423f26)
***
In the first image you can clearly see the result of the wiring efforts. No cables in the way of detection or movement. This solution effectively solves the cabling problem and makes the panel easily detachable for easy maintenance. As well all the cables were soldered and taped so no tug of war can pull them apart.

Furthermore, the way this was wired includes soldering all the selection and signal cables together, excluding the enable cables which gives us control over which board we are reading from.

*Final Updates
The screen has finally been obtained and its undergoing testing currently and I will have to code a GUI for it soon. 
***
https://github.com/user-attachments/assets/4e1d887c-25b7-4a53-9e9e-4b82757d7810
![WhatsApp Image 2024-09-10 at 00 50 24](https://github.com/user-attachments/assets/4dbe20bb-f8a7-45f4-b696-f8039a21d0fc)
***
Its also been attached to the enclosure and It'll get the job done.
***
Second, The control panel has been attached and powered. With the RPI being powered through a 12v to USB converter as to not subside the voltage regulator and the 5V power supply powering the PCBs, the project will have enough punch to get It's gambit going. The power to the PCBs is going through a relay for an extra bit of control. Adding to that the electromagnet has been wired to a controlled 12V pin on the ramps board to be controlled along with the stepper motors.
***
![WhatsApp Image 2024-09-10 at 00 21 38 (1)](https://github.com/user-attachments/assets/c69881a1-5509-4350-a658-1de595045fbb)
![WhatsApp Image 2024-09-10 at 00 21 38](https://github.com/user-attachments/assets/0c56e65e-7523-4bb4-ae57-69c6667cc37a)

***
Finally, the chess poster/sticker has been printed and attached. Feast your eyes on these.
***
![WhatsApp Image 2024-09-10 at 00 21 33 (1)](https://github.com/user-attachments/assets/628d49a7-9663-4d23-8ab2-962e9c1bf1d7)
![WhatsApp Image 2024-09-10 at 00 21 33](https://github.com/user-attachments/assets/0f323953-fcd0-4d82-a116-a5d8461e4213)

![WhatsApp Image 2024-09-10 at 00 21 20](https://github.com/user-attachments/assets/56919375-3cf6-4359-ba94-efe786c54e89)
***
It not only looks dashing with its deep blacks, but also covers up the wiring beneath it which is always a pro.

# Code
I've just yet arrived to dubai so the code is still a work in progress however some mock ups are present in the repo. Adding to that the ROS package has been committed from the RPI and is yet to see some action. However the code present for the ramps board communicates its data over topics and is controlled through them. This we'll get into more on the next update.

