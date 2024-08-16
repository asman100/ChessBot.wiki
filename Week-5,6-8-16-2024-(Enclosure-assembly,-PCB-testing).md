Sorry for delays on last weeks update. Unfortunately, I tore my ankle so work has been tough to get done. However I'm pushing through and managing.

# Enclosure assembly
So this is the start of assembling all the acrylic panels for the casing of the project. Though it is quite large this is merely a prototype for what i can imagine with the knowledge i now possess good be a much smaller solution to this very problem. I would later realize the acrylic panels are rather flimsy and need extra support to keep them straight and fixed, which is a problem I will attempt to fix in the days to come.
***
![WhatsApp Image 2024-08-16 at 17 14 44 (4)](https://github.com/user-attachments/assets/6ad87587-c059-4ba3-839a-4efb56b9beef)
***
These are the new mounts for the gantry which are easier to mount on the gantry first then on the board rather than having to do it all in one shot.
***
![WhatsApp Image 2024-08-16 at 17 14 44](https://github.com/user-attachments/assets/a3b08b2f-0f6d-4e52-98f0-834830dee01f)
![WhatsApp Image 2024-08-16 at 17 14 44 (3)](https://github.com/user-attachments/assets/8a1e02db-b6c5-4d2e-99e3-570dfbead9ab)
***
This is the new Y-stop mount.
***
![WhatsApp Image 2024-08-16 at 17 14 44 (2)](https://github.com/user-attachments/assets/e5aea64f-d242-4d3f-b806-4a0aaf1de41d)
![WhatsApp Image 2024-08-16 at 17 14 44 (1)](https://github.com/user-attachments/assets/103214f3-ec61-4c51-99b1-f7d1915c9aee)
***
These are the corner mounts for the magnets on the top cover for the casing. They are effective at keeping the top layer attached and provide easy access to the insides for quick adjustments. However small adjustments need to be made for the design to fit better and stay fixed.
***
![WhatsApp Image 2024-08-16 at 17 14 43 (6)](https://github.com/user-attachments/assets/e37e6cd2-6210-470e-8f23-52f362f1f9c1)
***
Following is the discovery that the Pulleys I was previously using were in fact slightly larger than the bore of the motor which was causing huge issues when everything was bolted into the board.
***
![WhatsApp Image 2024-08-16 at 17 14 43 (5)](https://github.com/user-attachments/assets/88eab3e1-60e7-4cc6-a420-b91d1d592b87)
***
These are the side mounted supports for the top layer to attempt to fix the flimsy acrylic issue. Though further adjustments are to be made to this design.
***
![WhatsApp Image 2024-08-16 at 17 14 43 (4)](https://github.com/user-attachments/assets/683b125d-eeeb-41c3-afa4-096f7505b7fc)
***
This is a look at what the gantry looks like in the case.
***
![WhatsApp Image 2024-08-16 at 17 14 45](https://github.com/user-attachments/assets/258e24be-7156-4d89-a790-a2fe2676fba5)
![WhatsApp Image 2024-08-16 at 17 14 44 (6)](https://github.com/user-attachments/assets/88569a7f-abbd-460f-92a6-12ccc1edb0fe)
![WhatsApp Image 2024-08-16 at 17 14 44 (5)](https://github.com/user-attachments/assets/259fcb61-ac4b-4c4f-8791-4b44e85e3a17)




***
This is a sum up video showcasing the current state of things in the enclosure.
***
https://github.com/user-attachments/assets/8c36d4f5-7989-4302-b62e-bf864584fb1f


# PCB Testing
Testing the sensors on the PCBs this week has not gone to plan. Its a setback but one that hopefully leads us to a better path. The following are the soldered PCBs with all the reed switches and the 16 channel Mux. The issue i faced was floating values from the reed switches, which i quickly countered with using a pull down resistor setup. However, that was not the only issue as some switches triggered and some failed to do so. The issue was that these reed switches even though they looked mostly okay on the outside, the force of their pins being bent and soldered effectively rendered them useless. So however sad it is we must shift back to the old design of using Hall effect sensors, A3144 sensor to be exact which is tested in the video towards the end.
***
![WhatsApp Image 2024-08-16 at 17 13 41](https://github.com/user-attachments/assets/92e30ca7-04b6-407b-8fd0-37053fa31c8d)
![WhatsApp Image 2024-08-16 at 17 13 40](https://github.com/user-attachments/assets/0aaa0f2f-d07a-45b7-beaa-fb4355ca4c06)
![WhatsApp Image 2024-08-16 at 17 13 41 (1)](https://github.com/user-attachments/assets/88ed5d43-10b9-4de8-9588-71b43738afb1)
![WhatsApp Image 2024-08-16 at 17 14 43 (3)](https://github.com/user-attachments/assets/a6a7f47b-9c6c-488d-b5a7-e1ff31811b2a)
![WhatsApp Image 2024-08-16 at 17 14 43 (2)](https://github.com/user-attachments/assets/3f25c555-f5dd-4e53-8e2e-58513496d661)
![WhatsApp Image 2024-08-16 at 17 14 43 (1)](https://github.com/user-attachments/assets/5101dab3-e690-4bad-85a4-17ca9b37273a)
![WhatsApp Image 2024-08-16 at 17 14 43](https://github.com/user-attachments/assets/28dac8b0-e10e-4304-9d7b-b0147327b35f)
***
New Schematic
***
![image](https://github.com/user-attachments/assets/98844e8f-887d-4c9e-8bfe-408ffaa8c2a1)

***
However the added complexity of having one more pin makes it a more difficult board to route and produce on a single layer. However we will hopefully see the results next week. Though the tested ratings on these sensors promise to make them effective in this application and withstand more of a beating than the reed switches.
*** 
Testing Sensor
***
https://github.com/user-attachments/assets/ec3b8346-8995-49c1-a59b-4ad52cb9396f


