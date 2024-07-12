## Welcome to the first post of this wiki dedicated to the development of my chess robot! So as we discussed prior in the literature review we will be using CoreXY control theory to operate the 2D gantry. CoreXY is a popular control method for some 3D printers, but we'll only be operating it in 2 dimensions. CoreXY is unique as it uses both motors in tandem to move in X and Y without needing to have motor mounted on the end effector beam as seen in the following image from CoreXY documentation:



***
![image](https://github.com/user-attachments/assets/c10ceed4-b673-4a02-98f2-3e2ecc83d45d)
> https://corexy.com/theory.html
***


Anyways it made sense to start off with the mechanism so that everything else in the project would take shape around it. Here is a preview to the prototype gantry, bar some bolts and nuts:

***

![image](https://github.com/user-attachments/assets/c509a356-a058-443e-bf40-305bbe99e4b8)
***
The gantry is built to be accessible to anyone that has access to a 3D printer and 3D printer parts. We are using standard 2020 V-slots for the framing and Gantry Carriages designed by Open Builds. Attaching to those are some self designed parts to hold all the pulleys and idlers for the belts, Such as the following:

***
## Right Carriage attachment:

![image](https://github.com/user-attachments/assets/138eb2d6-428e-46c2-b146-860f6f5a5e03)
![image](https://github.com/user-attachments/assets/3b1ed65c-1e0b-435d-877d-ca95df82cbb1)

***
### Left Carriage attachment:

![image](https://github.com/user-attachments/assets/2ecd892e-7bf6-4619-b4a2-3e6ed2e91bbc)
![image](https://github.com/user-attachments/assets/41a18f5d-83b3-492f-9a85-e1d1e2f8ab25)


***
### Corner Stabilizers:

![image](https://github.com/user-attachments/assets/e93c104a-a199-4de5-aee0-b5f6ebf10a0f)
***
### End Effector:

![image](https://github.com/user-attachments/assets/9f2cacd4-a265-4d15-893c-c519b170ef19)

![image](https://github.com/user-attachments/assets/7ad500cf-a5db-40ba-bd45-cea314206a9f)

 ***
As you can see the End effector has clamping plates to keep the belts secure and the electromagnet is gracefully attached to the top. 
However at the back it's all business with screws keeping everything tight.

***
### Nema 17 Plates:

![image](https://github.com/user-attachments/assets/e39a1eac-5eb8-451b-99a2-2dd7bfdf1239)

***
I've even designed plates to offset the Nema 17 Stepper Motors and the starting Idler and Pulley from the frame.
*** 
![image](https://github.com/user-attachments/assets/a93f32a7-975b-4568-b6c7-863bb57fa1ba)
***
There are numerous amount of parts in this assembly and more nuts and bolts than we can count however its all belted up to show that it is almost identical to the CoreXY diagram I've shown previously.

In the next blogpost we'll hopefully have our first parts and more progress on the enclosure. 