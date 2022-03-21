sj
- hi am considering adding a second bitbang port on mint
- will be for the telescope project tec-scope. need some advice. 
- two rotary encodes feed four data ports which mont will convert to x and y then turn this into x200 async asci codes like gcode in printers to tell stellerium where the telescope is pointing.

CJ
OK, so you have serial streams of x and y data coming into the TEC? I wouldn't use another bitbang, I'd use 2 x 6850's with interrupts.
I have done the circular buffered serial interrupt code for the 6850, no big deal to have two instances. 
 I guess Stellerium will need a serial port too? Then is it 3 serial ports?

sj
the xand are not serial streams sorry they a two pairs of phase shifter dc pulses. 600 pulse pairs per revolution. this will be geared to a larger disk on the shaft of the telescope. as the telescope is moved the out of phase pulse pair from x is fed to 2 ports and y pulse pair is fed to the next 2 ports. this info is maths converted in mint to astronomy conordiants then in ascii codes that are up loaded via a second com port to a laptop running a serial plug in for free stellerium which then moves the cross hairs on the star map. two 6860 sounds better. i know reading the 4data ports will be very busy as slight movement abd result in huge pluse trains. when its converted the final ascii update is tiny.

cj
That sounds like a very cool project!

sj
i hope so. i have a 12 inch reflector telescope at home and access to smaller reflectors, no refactors. the small ones are really cheap to pickup. its easy enough to point and look but one never knows what there looking at. well know with mint we can. later can add stepper or dc motors, track objects, add a joy stick, more addons lol
the mint code ?
You sent
?
You sent
reads serial port, a second bit bang and say mod the ? into   ?< and ?> commands

cj
It was always the idea with MINT (well my idea anyway) to add buffered serial interrupts to it, the first pass was to get it going in 2k for the basic TEC-1.
I did the buffered serial interrupt code a while ago but have yet to incorporate it into MINT, now I will have to consider more than one serial port as well! I will leave the implementation in MINT to John.
Obviously MINT will need to become bigger if it has to handle APU and serial buffered comms!

sj
cant get bigger must fit in 2k. haha!!! 🤪
You sent
i know its hard. johns a genius

cj
Craig replied to you
Original message:
i know its hard. johns a genius
Craig Jones
And very determined to get it to fit in 2k!

sj
well there two camps. 1d and southern crss   for ram
You sent
and eafer for the chip u sent.
You sent
so much to do. am so glad ur helping.


