# ARYANKOMATI_2025B5PS1511H_AVIONICS
SEDS BPHC Avionics Induction Tasks – Python data analysis and Arduino-based monitoring system
//TINKERCAD LINK
https://www.tinkercad.com/things/5rG1EJQpMLJ-aryankomati2025b5ps1511havionicstask2?sharecode=I3Fl2oeiEqyJ6Q-mthgHExJJrlJJ2iEfxtdyJWmg40U

TASK 1 BREIFED

--What it asked for
-Task one required us to plot a graph between the time and depth.

--What I did
-Firstly we had to write the code to read the csv file which was sent.
-Next after writing the code I realised that it wouldnt read them as integers so I looked through the csv file and found out that there was a line with no value given to it.
-The next step was to convert this into integers cause we cant do any plotting if it assumes the values to be of string type.
while also CHANGING the line with no value into NAN. If i had deleted it then all columns would hve shifted by one which would have caused an error in my graph.
-Next after plotting the graph once i observed that there were two specific values which were abnormally different than the rest so to fix this I changed them with the avg of their neighbouring values. I also changed the NAN the same way.
-The task also required that we smoothen the graph from the random noises so the next step was to copy the readings into another variable and smoothen it. I smoothened it using the 5 point average.
-Now all that was left was to plot and animate.
-I plotted it by myself but I didnt know how to animate it. Plotting was taught to us in our class(MSC PHY). I then learnt the codes required for this.
-You first define variables with no values inside and then go onn adding new values. This could be done by loops too but the task specified that 1 point must be plotted per second this required us to use another variable which increments by 1 every 1000 milliseconds ie 1 sec.
-The code and the graph has been uploaded :).



TASK 2 BREIFED

--What it asked for
-We had to make a circuit that could determine if its storm or open sea or if its charybdis while also coding for the button which dropped an anchor which told that they were safe.

--What I did
-Firstly I quickly connected everything that was required for the task as i knew how to do so from the ARC's induction task.
-Now I first declared the pins which were connected.
-Next I defined all the states we would tackle in this task which would make it easier for us to define later onn.
-I then initialised everything.
-Next I did it one by one I first wrote logic loops for the storm cause i knew that i could copy paste the same code for charybdis with some minor changes.
-One mistake which I made initially was i didnt code the anchor alongside. I first coded for different possiblities without the anchor which then led to me wasting time later onn figuring out what needed to be changed with anchor.
-I did the same for Charybdis but for charybdis we first had to calculate the distance which couldnt be done directly. We first had to trigger the signal which would then be recorded by the time elapsed for it to bounce back and come back again. 
I then calculated the distance using the time it took for half of it cause it bounced back so the distance we need is just the half of it.
-Next as i earlier mentioned the code was the same. 
-Now came my biggest mistake i didnt read the file properly. We even had to raise the anchor. I tried doing so but the button wouldnt work. I then went through the code searching for bugs for the button when i found bugs in my logic which had to be fixed. Then later i had no clue what to do so i learnt about it. Then fixing the button problem and also writing all the button logic loops then and there reducing my problems.
-The code and image have been uploaded and the link to the tinkercad file is at the top :).




