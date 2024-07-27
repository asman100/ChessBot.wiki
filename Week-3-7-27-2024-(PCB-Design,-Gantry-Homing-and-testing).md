
# PCB
Hello fellow chess enthusiasts. So this week I've been working mainly on designing the PCB that will hold all the reed switches and multiplexers for detection. So you might ask me why not use Hall effect sensors and how does that work. Hall effect sensors where replaced to reduce complexity as i only need a yes or no answer for there being a "magnet" there, which is obviously the magnet on the back of the piece. Multiplexers are just there to help me deal with 64 inputs and reduces them down to a mere 16 with 4 enable pins.

***

 So where is the design you might ask.
In the following image you'll find my initial schematic.
***
![image](https://github.com/user-attachments/assets/d51ef71f-b3ea-4051-9e57-08273355648e)
*** 
It's alot to take in I know. However all these connections proved to be kind of a futile effort as no one will make me a PCB this big anyways. Here are images of the 2D and 3D design either way.
***
2D:
***
![image](https://github.com/user-attachments/assets/c263f05f-6643-4667-80b0-380431fc49b3)
***
3D:
***
![image](https://github.com/user-attachments/assets/f238e788-3270-48a1-8843-4338c3050681)
![image](https://github.com/user-attachments/assets/ed9f18d2-b0e1-42dd-8598-4e174844183b)
***
So pretty I know the traces look amazing on that PCB.
However I was too ambitious with my expectations for the local market fabricating this at a reasonable price.
So we moved to splitting it into 4 smaller but just as effective PCB, and here are the images for that.
***
Schematic:
***
![image](https://github.com/user-attachments/assets/d68078ca-6d8b-4dbb-b232-107e420caa5a)
***
I think even an experienced electrical engineer can understand my struggles doing all these wires. Can't imagine the parts on this thing.
***
2D:
***
![image](https://github.com/user-attachments/assets/cd7fde8f-54cf-468c-b388-1055df26c5a2)
***
The Design here is literally a quarter of the previous PCB slightly shorter to account for overlap. Each quarter of the grid gets its own multiplexer and power supply input. Ofcourse these are placed on edges and on the other side to account for any clearance issues we could have.
***
3D:
***
![image](https://github.com/user-attachments/assets/74b8018e-c872-4a7f-be2b-9f1bed103bac)
***
The PCB though simple just looks so aesthetic in my opinion. However we are waiting on a reply from a few suppliers on pricing to get this done. So hopefully maybe next weeks update will contain information on this.
***
# Gantry Homing
Moving on to the more exciting topic, the moving bits. So this week not much has been done other than a few tune ups to the chassis and testing. 
Oh and we got it to move accurately and dependably across the X,Y axes. 

So now we have an "interface" to command the board to do our bidding. Oh and one more thing, though it was a pain I got the limit switches to work and the board on startup to identify "HOME."

Here's a short video of it doing that and going to a coordinate.
***

https://github.com/user-attachments/assets/d097a959-87d2-424f-8592-fd80095c14c1
***
Pretty cool huh? no 3D printing software needed just an engineer's spaghetti code.
***
Anyways next week we should have actual enclosure designs after confirming all the details of what it encloses, Perhaps even a PCB.
