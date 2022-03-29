## Forward

- Az Istenek áldásával and in dedication to my late father, uram Jusztin Istvan (Stephen Justin) Born 1932- RIP 2000, from Kiskunfélegyháza Magyarország Hungary, who later emigrated to Australia in 1962. 
- His passage into astronomy was in the late 1940s, he hand made an 8 inch reflector telescope with his friends. 
- Much later in 1976 when I was 13 years old, I saw a repeating advert in the TV week "Make your own telescope! by Astro Optical at Clarke Lane, Crows Nest, Sydney, NSW, Australia". 
- My dad took interest and 3 years later we finished building a 12.5 inch Fény-Vödör reflector telescope. 
- Id like to acknowledge Kiskunfélegyházi Csillagászati Egyesület; the local astronomy club in Kiskunfélegyháza. 
- Now 42 years later I hope to control this old telescope with a TEC-1, MINT and Stellarium star maps.    

## chat

feb2019
```
Peter Forth
- Please tell me a bit of your interests in Astronomy and Forth !
- your work with astronomy and forth is fantastic! 
- you can play with my little "planetarium" and add features if you wish. 
- I want to make a Celestial Sphere later and project the Stars on it. And probably later steer my 
Telescope through wifi, 
with nodemcu esp8266.
- https://github.com/PeterForth/Planetarium
- Please, write a bit of your astronomy interest and Forth interest in the Win32forth group, as a 
presentation of you! 
So the other members will see your activity and interest and respond and want to be friends too... 
we have many Astronomers in that group!
- Michel has an astronomy project on ForthWin also. 
- Iruata souza is astrophysicist 
- Roland Herrera is also hobby astronomer, 
- so we have lots of people interested, in astronomy graphs. 
- Write anything on the group inviting them to make a project together or telling the rest you 
are a star lover too. 
- I can imagine this will start up a nice interchange , and friendship !
- Michel Jean the professor from Canada started an own Stellarium (little) on ForthWin... 
- do not know how far he went. Of course we have Stellarium which is marvelous. 
- But then you tell me what else we would need for this project advance. 
- I have Arduino Mega2560, I use them to controll a Mearm Robot and other things, 
- I think it can be easy to control a stepper motor drive for 2axis for the telescope mount.


```


```
March 2022
Craig Jones

sj
- hi am considering adding a second bitbang port on mint
- will be for the telescope project tec-scope. need some advice. 
- two rotary encodes feed four data ports which mint will convert to x and y then turn 
this into x200 async asci codes like gcode in printers 
- to tell stellerium where the telescope is pointing.

cj
- OK, so you have serial streams of x and y data coming into the TEC? 
- I wouldn't use another bitbang, I'd use 2 x 6850's with interrupts.
- I have done the circular buffered serial interrupt code for the 6850, no big deal to have two instances. 
- I guess Stellerium will need a serial port too? 
- Then is it 3 serial ports?

sj
- the x and are not serial streams sorry, they a two pairs of phase shifted dc pulses. 
600 pulse pairs per revolution. 
- this will be geared to a larger disk on the shaft of the telescope. 
- as the telescope is moved the out of phase pulse pair from x is fed to 2 ports and y pulse pair is fed to 
the next 2 ports. 
- this info is maths converted in mint to astronomy conordiants then into ascii codes 
- that are up loaded via a second com port to a laptop running a serial plug in for free stellerium 
- which then moves the cross hairs on the star map. 
- two 6860 sounds better. 
- i know reading the 4 data ports will be very busy task as slight movement result in huge pluse trains. 
- when its converted the final ascii, the update is tiny.

cj
- That sounds like a very cool project!

sj
- i hope so. 
- i have a 12 inch reflector telescope at home and access to smaller reflectors, no refactors. 
- the small ones are really cheap to pickup. 
- its easy enough to point and look but one never knows what there looking at. 
- we'll know with mint 
- we can later add stepper or dc motors, track objects, add a joy stick, more addons lol
- ques re the mint code ? re this symbol ?
- reads serial port, so with a second bit bang and say mod the ? into   ?< and ?> commands

cj
- It was always the idea with MINT (well my idea anyway) to add buffered serial interrupts to it, 
- the first pass was to get it going in 2k for the basic TEC-1.
- I did the buffered serial interrupt code a while ago but have yet to incorporate it into MINT, 
- now I will have to consider more than one serial port as well! 
- I will leave the implementation in MINT to John.
- Obviously MINT will need to become bigger if it has to handle APU and serial buffered comms!
```


### ordered encoder
```
ORDER DATE
23 Mar, 2022
ORDER NUMBER
12-08416-96632
SOLD BY
eoxxwdit-3username, click for member's profile
ORDER TOTAL
AU $46.60
Size: 600p/r
Quantity: 2
Estimated delivery Mon 2 May - Fri 17 Jun

```

## Encoder spec

![](https://github.com/SteveJustin1963/tec-SCOPE/blob/master/pics/3-23-2.png)
```
- Power source: DC5-24V
- Shaft: 6*13mm/0.23*0.51"
- Size: 38*35.5mm/1.49*1.39"
- Output :AB 2phase output rectangular orthogonal pulse circuit, the output for the NPN open 
collector output type
- Maximum mechanical speed: 5000 R / min
- Response frequency: 0-20KHz
- Cable length: 1.5 meter
- Notice:AB 2phase output must not be directly connected with VCC, otherwise, will burn the output triode, 
because different batches, and may not have the terminal
   
### connection:

- Green = A phase, white = B phase, red = Vcc power +, black = V0
### Application:
- Is used to measure the rotational speed, Angle and acceleration of the object and the length measurement
Suitable for intelligent control of various displacement measurement, 
- automatic fixed-length leather automatic guillotine machines, steel cut length control, civil measured 
height human scale, Students racing robots


### Package included:
- 1 x Encoder Incremental Rotary Encoder
```


