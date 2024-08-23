# Enclosure Modifications
To Wrap up modifying the enclosure hopefully solving a lot of the problems I've been having with it, I replaced the front panel with a 3D printed one as the acrylic one was had such wrong dimensions from the manufacturer and was unfit to be included in the project. As you can see in the following images the new panel fits well and after tightening will look at its best.
***
![WhatsApp Image 2024-08-24 at 00 29 57 (1)](https://github.com/user-attachments/assets/4ef7073c-643c-4ba5-a36c-6f07a55dc9aa)
![WhatsApp Image 2024-08-24 at 00 29 57](https://github.com/user-attachments/assets/65234015-51c5-4069-8b37-320f2e8557b6)
***
The issue i had with the PCBs being mounted in the manner they are is they tend to droop a little bit at the edges which could cause the end effector to collide with them. Having already needed side supports for the top panel, I designed a support with an attachment for the PCBs to fit in which hold them up quite nicely.
***
![WhatsApp Image 2024-08-24 at 00 27 51](https://github.com/user-attachments/assets/3ae919e4-cdc0-41f8-8507-ffc7ce24ee4d)
![WhatsApp Image 2024-08-24 at 00 27 48](https://github.com/user-attachments/assets/cc76b705-7ba3-423c-bd0b-1d91f8ecff51)
***
The front panel needed supports and an accompanying case for the screen when it is installed. The case design was provided by Arduino and i modified it to include a support for the front side of the top panel to ensure it's correctly in place.
![WhatsApp Image 2024-08-24 at 00 27 52](https://github.com/user-attachments/assets/0016777e-8cf5-43bb-a500-9e9475b42501)
![WhatsApp Image 2024-08-24 at 00 27 53](https://github.com/user-attachments/assets/ed361516-d194-4e12-a48a-5dea1934b730)
![WhatsApp Image 2024-08-24 at 00 27 20](https://github.com/user-attachments/assets/ca2e691b-351b-47ab-8b5c-ca8c285eedef)
***
Following all that i added the power input to the enclosure and wired it up as shown below.
***
https://github.com/user-attachments/assets/1e7332e8-1871-47fe-a11f-d1641de93ac3
***
# PCB Testing
After Last weeks PCB debacle this week I received the new PCBs as well as had all the sensors attached. At first glance they were working fantastically with a test code. Though one board gave me some trouble with some bad solders between the mux and the board. However we had them all solved through and following are all the tests and the design as well which is included in the repo.
***
![WhatsApp Image 2024-08-24 at 00 27 53 (2)](https://github.com/user-attachments/assets/f604c8a9-e56c-4d13-a51b-a9908c6d0769)
![WhatsApp Image 2024-08-24 at 00 27 53 (1)](https://github.com/user-attachments/assets/816f5981-a512-4ef0-8943-a1161989b696)
***
This is the First PCB test I did.
***
https://github.com/user-attachments/assets/d6e40598-ea4b-4163-b678-4e2ad5c57122

***
2nd PCB
***
https://github.com/user-attachments/assets/a37d5c15-1942-42ed-9109-d153a0584691

***
3rd PCB
***
https://github.com/user-attachments/assets/ae7bb7c3-75f1-4eb2-bf83-9a9e5b3bd351


***
4th final and faulty PCB
***
https://github.com/user-attachments/assets/56c24d81-548e-476d-aa2d-71f84ee1b574


https://github.com/user-attachments/assets/9b1f9c85-48f4-40a4-8674-306bfbaa235f
***
At this point in testing the PCBs look promising, providing accurate results with no interference from neighboring pieces which is essential. Though it makes it imperative that the piece be mostly towards the middle of the square, it's a fair tradeoff for accuracy.
***
# Wrap up
Finally after all of them were tested and mounted and all modifications were made, this is the resulting look.
***
![WhatsApp Image 2024-08-24 at 00 27 19](https://github.com/user-attachments/assets/d9045f93-2551-479b-8016-50fe538f9a7f)
*** 
If i say myself i am excited to wire up and code this thing. Hopefully next weeks updated will contain all the wiring nightmares and some beginner code for getting the chess operation underway.