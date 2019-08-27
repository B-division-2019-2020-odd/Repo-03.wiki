# Engineering exploration 2019
## B Division group 03
## Need Statement:WHITE BOARD CLEANER
 The objective here in is to reduce the man-power involved in cleaning white boards after use. Though the use of smart boards is increasing, many institutions in the developed and developing world still make use of white boards. The Autodesk software was used for the CAD drawing and thereafter the design analyses and fabrication were done. The auto-board was designed to be powered by a single phase 0.6 HP electric motor. The chain drive parameters were determined based on estimations of the centre distance between the sprockets, the required cleaning time, number of sweeps, total number of chain links and the expected performance. The cleaning efficiency of the auto-white board cleaner is estimated to be better than the manual operation when the equipment is fully completed. 
## Keywords: 
  Whiteboard, Swapper, Microcontroller, PIC, LCD, DC motor
## Degrees of mechanization are of two sorts, viz.
 • Full mechanization.
 • Semi mechanization.
 In semi mechanization a mix of manual exertion and mechanical force is required though in
 full mechanization human cooperation is extremely negligible.
## OBJECTIVE
 To reduce the work and time required to erase the blackboard so as to ease the problems of
 teachers as well as students.
 This Project can be further modified into a gesture controlled eraser by using camera and
 DSP processors so as to identify the position or changing location of the users hand and
 make the duster do so. This project can also be modified to clean board as present in
 colleges, conference and seminar hall which is a technical job for any human to perform.
##  PROPOSED SYSTEM
We propose a framework to interface the mechanical parts of the mechanical erasing
framework with micro controllers to upgrade it into automation as opposed to manual. We
are utilizing small scale controller to interface the board deleting component. The principle
segments of the framework can be recognized as 8051 Microcontroller, encoder and
decoder (remote transmission) and L293d engine driving IC. The beginning stage
incorporates the switches which will be utilized for course of the duster with the encoder IC
in order to encode the given input by the client into appropriate configuration for
transmission. The microcontroller utilized is 89C51.The yield created by encoder at the
transmitter is after it gives to the microcontroller port. Whenever someone presses the switch
then it gives the data to the encoder which encodes it into legitimate arrangement. The sign
is transmitted to the collector segment. The info is then decoded utilizing decoder. The
location lines of encoder and decoder are set at 0 in order to empower the data exchange
between them. The decoded bits are after gives to microcontroller which then correct it for
the course given by the client and produces appropriate yield for the L293d to execute. The
L293d then gives the supply to the engines as indicated in the yield of the microcontroller
and the development begins. Whenever someone give the voice command then its gives the
data to the encoder. The command is then decoded utilizing decoder. The decoded
command is after gives to microcontroller and swapper can move.
