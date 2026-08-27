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



