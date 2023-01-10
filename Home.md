
# Random stuff

## resolution of interpolation of code
There are a few different ways to make the code more accurate to say 0.1 degrees, depending on the specifics of the application and the data that the code is working with. Here are a few options:

Increase the resolution of the lookup table: The code uses a lookup table to map ADC values to angle. One way to increase the accuracy of the code is to increase the resolution of the lookup table by adding more entries. This will allow the code to more accurately interpolate between values in the table.

Use a more accurate interpolation method: The code uses linear interpolation to estimate the angle from the ADC value. Using a more accurate interpolation method such as a polynomial or spline interpolation can improve the accuracy of the code.

Use more decimal places: The code currently uses a single decimal place for the final temperature reading. Using more decimal places in the final temperature reading will increase the accuracy of the code.

Use a cct with higher accuracy: The accuracy of the final angle reading is limited by the accuracy of the sensor. Using a more sensitive angle pulse cct with higher accuracy will improve the overall accuracy of the code.

This code uses the same basic structure as the previous example, but with different values in the lookup table and a different variable name. Here, the ADC values are used to interpolate an angle between 0 and 18, with a resolution of 0.1 degrees. Please note that, the angle_lookup table values should be replaced with actual data.

```
float interpolate_angle(int adc_val)
{
    // Lookup table with higher resolution
    int Lookup[19] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18};
    // Angle values corresponding to the above ADC values
    float angle_lookup[19] = {0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0, 17.0, 18.0};
    for (int i = 18; i > 0 ; i--) 
    {
    if (Lookup[i - 1] > adc_val) 
    {
        // Using linear interpolation
        float angle = angle_lookup[i-1] - (((float)(adc_val - Lookup[i-1]) / (float)(Lookup[i-1] - Lookup[i])) * (angle_lookup[i-1]-angle_lookup[i]));
        //Rounding off to 0.1 degree
        angle = round(angle * 10) / 10;
        return angle;
    }
    }
}
```
Here's an example of how the code could be modified to interpolate an angle between 80 and 130 degrees, using a pair of 8-bit integers to store the result and the lookup table. In this example, I changed the range of the angle from 0-18 to 80-130, the lookup tables are also updated to the new range, and I used a pair of 8-bit unsigned integers to store the result and the lookup table. The resolution of the interpolation remains the same, 0.1 degree.
Keep in mind that as you're using 8-bit integers, you will be limited by the range of the integers(0-255) which you are using. If the value of angle exceeds 130 then the function will return the maximum value i.e. 255.
```
#include <stdint.h>

uint8_t interpolate_angle(uint8_t adc_val)
{
    // Lookup table with higher resolution
    uint8_t lookup_adc[51] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50};
    // Angle values corresponding to the above ADC values
    uint8_t lookup_angle[51] = {80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130};

    for (int i = 50; i > 0; i--)
    {
        if (lookup_adc[i - 1] > adc_val)
        {
            // Using linear interpolation
            uint8_t angle = lookup_angle[i - 1] - (((float)(adc_val - lookup_adc[i - 1]) / (float)(lookup_adc[i - 1] - lookup_adc[i])) * (lookup_angle[i - 1] - lookup_angle[i]));
            return angle;
        }
    }
}
```




# Astronomy
## arcsecond 
An arcsecond is a unit of angular measurement that is equal to 1/60 of an arcminute and 1/3600 of a degree. In other words, there are 3600 arcseconds in one degree.

Arcseconds are commonly used in astronomy to express small angles or angular separations. For example, the angular diameter of the Moon as seen from the Earth is approximately 0.5 degrees, or 30 arcminutes, or 1800 arcseconds. The resolution of a telescope or other optical instrument is often expressed in arcseconds, with higher numbers indicating better resolution.

One way to think about arcseconds is as a measure of the angle subtended by a small object or feature at a given distance. For example, if you are viewing a distant object through a telescope, the size of the object in arcseconds will depend on its distance from the telescope and the size of the telescope's objective lens or mirror.

To count 1 arcsecond accuracy with a +/- 0.5 arcsecond error, you will need to use a gear ratio that produces a sufficient number of pulses per arcsecond. The required gear ratio will depend on the number of pulses per revolution produced by the encoder and the desired accuracy of the measurement.

To calculate the required gear ratio, you can use the following formula:

gear ratio = (pulses per arcsecond) / (pulses per revolution / 360 degrees)

For example, if the encoder produces 600 pulses per revolution and you want to achieve 1 arcsecond accuracy with a +/- 0.5 arcsecond error, you will need a gear ratio of at least:

gear ratio = (3600 pulses/arcsecond) / (600 pulses/revolution / 360 degrees) = 6

This means that you will need to down gear the encoder by a factor of at least 6:1 in order to achieve the desired accuracy.

Keep in mind that this is a minimum requirement, and you may need to use a higher gear ratio or implement additional measures (such as calibration or error correction) in order to achieve the desired accuracy in your specific application.

## Sun
The angular diameter of the Sun as seen from the Earth is approximately 0.53 degrees, or 31.8 arcminutes, or 1911 arcseconds. This means that if you were to view the Sun through a telescope from the Earth, it would appear to be 1911 arcseconds in size.

Keep in mind that the angular diameter of the Sun can vary slightly due to the elliptical shape of the Earth's orbit around the Sun. At its closest approach to the Earth (called perihelion), the Sun's angular diameter is slightly larger than at its farthest point (called aphelion). However, the difference in angular diameter is relatively small and is not noticeable to the naked eye.

It is important to use caution when observing the Sun, as looking directly at the Sun can cause serious eye damage. It is recommended to use special solar filters or indirect viewing methods when observing the Sun.

## Mars
The angular diameter of Mars as seen from the Earth can vary significantly due to the elliptical shape of Mars' orbit around the Sun. At its closest approach to the Earth (called perihelion), Mars' angular diameter can be as large as 25.1 arcseconds. At its farthest point (called aphelion), Mars' angular diameter can be as small as 3.5 arcseconds.

The average angular diameter of Mars as seen from the Earth is approximately 15 arcseconds. However, this value can vary depending on the specific location of Mars in its orbit and the position of the Earth relative to Mars.

It is important to note that the angular diameter of Mars as seen from the Earth is much smaller than the angular diameter of the Sun. This means that Mars appears much smaller in the sky and is more difficult to observe than the Sun. The best time to observe Mars is when it is at its closest approach to the Earth, which occurs approximately once every two years. At this time, Mars will appear larger and brighter in the sky and will be easier to see with a telescope or other optical instrument.

## Earth
The speed of Earth's rotation, or the angular velocity of the Earth, is approximately 0.00417 degrees per second. This is equivalent to approximately 15 arcseconds per second. The Earth's rotational speed is not constant, and can vary slightly due to a number of factors such as the gravitational pull of the Moon and the Sun, the distribution of mass within the Earth, and the Earth's axial tilt. However, the overall rotational speed of the Earth is relatively constant over time, and the variations are small enough that they are not noticeable to most people. The Earth's rotational speed determines the length of a day, which is defined as the time it takes for the Earth to make one complete rotation on its axis. The length of a day is approximately 24 hours, or 86400 seconds. This means that the Earth's rotational speed is approximately 15 arcseconds per second, or 86400 seconds per day.

## Field of view (FOV) 
is a measure of the amount of sky that is visible through a telescope or other optical instrument at a given moment. It is usually expressed in degrees, arcminutes, or arcseconds. The field of view is determined by a combination of factors, including the focal length of the telescope, the size of the eyepiece, and the eyepiece's field of view. A larger field of view allows you to see a wider area of the sky at once, while a smaller field of view allows you to see a narrower, more detailed area.
In general, telescopes with shorter focal lengths (such as refractors) have wider fields of view, while telescopes with longer focal lengths (such as reflectors) have narrower fields of view. Eyepieces also have an impact on the field of view. Eyepieces with a wider field of view will produce a wider field of view in the telescope, while eyepieces with a narrower field of view will produce a narrower field of view. The field of view is an important consideration for astronomers, as it determines how much of the sky can be seen at once. It is also important for photographers, as it determines the size of the area that can be captured in a single photograph.
To find the angular field of view through a telescope eyepiece, you need to know the eyepiece's field of view and the telescope's focal ratio. The angular field of view of an eyepiece is usually marked on the eyepiece itself or in the manufacturer's specifications. If you don't have this information, you can estimate the angular field of view by using the formula:
```Angular field of view (in arcseconds) = (Eyepiece field of view in degrees) / (206265 / Focal ratio)```
For a 35mm eyepiece with a field of view of 50 degrees and a telescope with a focal ratio of f/5, the angular field of view would be approximately:
```(50 degrees) / (206265 / 5) = 2.46 arcseconds```
Keep in mind that this is just an estimate, and the actual field of view may vary slightly depending on the eyepiece and telescope.

## Alpha Centauri 
is a star system located about 4.37 light-years from Earth, so it is not visible to the naked eye. However, if you were able to see Alpha Centauri through a telescope, the angular size of the system would depend on the distance between the Earth and Alpha Centauri, as well as the size of the telescope's field of view. Alpha Centauri A is a star located in the Alpha Centauri star system, which is about 4.37 light-years from Earth. If you were using a telescope with a field of view of 2.46 arcseconds and the distance between the Earth and Alpha Centauri A was 4.37 light-years, the size of Alpha Centauri A in the eyepiece would be approximately 0.003 inches.

To calculate this, you would use the formula:
```Size in eyepiece (in inches) = (Angular size of object in arcseconds) / (Field of view in arcseconds)```
Plugging in the values for Alpha Centauri A and the eyepiece field of view, you get:
```(0.007 arcseconds) / (2.46 arcseconds) = 0.003 inches = 0.0762 millimeters```
Keep in mind that this is just an estimate, and the actual size of Alpha Centauri A in the eyepiece may vary depending on the specifics of the telescope and eyepiece.

## The magnification 
of a telescope is a measure of how much an object is enlarged by the telescope. A higher magnification allows you to see more detail in an object, but it also makes the image dimmer and reduces the field of view.

The magnification of a telescope is determined by the focal length of the telescope and the focal length of the eyepiece. It is calculated using the formula:
```Magnification = (Telescope focal length) / (Eyepiece focal length)```
For example, if you have a telescope with a focal length of 1000mm and an eyepiece with a focal length of 25mm, the magnification would be ```40x (1000 / 25 = 40).```
To see detail in an object, you will need a magnification that is high enough to resolve the details of the object. The amount of magnification you need will depend on the size and distance of the object, as well as the quality of the telescope and eyepiece. In general, a magnification of 50-100x is sufficient to see detail in most objects, but some objects may require higher magnifications. It is important to note that using too much magnification can actually make the image worse, as the image can become distorted and blurry due to atmospheric conditions and the limitations of the telescope and eyepiece.



## encoder counter chip
- https://www.usdigital.com/products/accessories/interfaces/ics/




## Iterate
- from a map location slew scope to that position, issues x.200 commands that tec1 turns into x an y and then into motor control
- track a position in motion. compensate for earths rotation. satellite tracking different problem
- joystick slew scope to new positions 
- remote control over modem, using defined protocols, TCS - Telescope Control System
- camera mount + camera
- photo compositing on pc
- MINT code with and without APU help
- 7 Congruent Circles In A Regular Hexagon, use microwave oven glass.
![circle-32_42926_lg](https://user-images.githubusercontent.com/58069246/191688868-d8030041-259c-4365-8445-d773df714613.gif)


### References
- https://www.google.com.au/sky/
- https://edu.kde.org/kstars/
- https://www.indilib.org/
- https://www.tiesncuffs.com.au/pages/custom-embroidered-patches?gclid=Cj0KCQjw-daUBhCIARIsALbkjSZYO9V_ij_ypJlVEb1Inib6CAAIR20-39V1JrN4Nm-13fe0FwE5aqgaAheQEALw_wcB
- https://github.com/SteveJustin1963/tec-Stepper-Motor-Control
- https://www.facebook.com/rDUINOScope/
- https://github.com/PeterForth/Planetarium 
- https://joecreager.com/control-an-h-bridge-with-forth/
- https://www.facebook.com/groups/623556744820045
- https://www.facebook.com/groups/2225595150855239
- https://www.facebook.com/Kiskunf%C3%A9legyh%C3%A1zi-Csillag%C3%A1szati-Egyes%C3%BClet-124849427661821/
- http://stellarium.org/
- https://www.hackster.io/neil-pollard/sky-finder-a-lego-alexa-gadget-to-discover-the-night-sky-879e46
- https://www.instructables.com/Control-Your-Telescope-Using-Stellarium-Arduino/
- https://www.facebook.com/profile.php?id=150875201997704&ref=br_rs
- https://create.arduino.cc/projecthub/dEskoG/rduinoscope-4d399c
- https://github.com/ForthWin/Forth2020UsersGroup/blob/master/ASTROLAB.F?fbclid=IwAR1WDOtVrYgl-IU7aDVg-y2659sf4HU1BfC0qWDlf0LNyo6Y_k4kRzJZ4yA
- https://makezine.com/projects/build-a-backyard-dobsonian-telescope/
- https://www.celestron.com/pages/celestron-pwi-telescope-control-software
- https://www.astronomywa.net.au/different-types-of-telescope-mounts.html
- https://onstep.groups.io/g/main/wiki/4414
- https://www.ngc7000.com/telescope-motorization.htm
- https://www.ngc7000.com/docu-skypikit/EN/EN_200226_DobsonPushtoBoard.pdf




## Activity log

## 25.12.22
Last week, I purchased an old DIY 8-inch reflector telescope for a project I am working on. The telescope cost $30 and came with a spare 8-inch mirror, but did not include an eyepiece.

This will be the first test for my astronomy project and I am excited to explore the celestial objects that can be viewed through it. I am looking forward to learning more about telescopes and the technology used to observe the night sky. I hope to use the skills I gain from this project to further my understanding of astronomy and share my knowledge with others in the field.

spec 8 inch mirror is 200mm, focal length is 1m therefor its 1000/200=5 or F5

## 22.9.22 
I am currently investigating different methods for counting rotary encoder movement, including the use of a counter with a flip-flop circuit. I am considering the pros and cons of using interrupts versus other methods, and also exploring the potential use of DC motors versus stepper motors.

In my research, I have looked into the ASCII codes for the LX200 telescope and considered various IO port options. I am working to determine the best solution for my project, taking into account factors such as accuracy, efficiency, and cost.

## 17.9.22 
I recycled a broken foot massage machine for the 24V DC motor and worm drive. Now I need another one, or I maybe try using a stepper motor instead. I'm considering trying both options

## 23.3.2022 
ordered 2 rotary encoders, 600p/r

## 1.3.2022 
chat with Craig Jones: I am designing a telescope control system that uses serial communication and interrupts to manage incoming data streams. I am considering using the Motorola 6850 Asynchronous Communications Interface Adapter (ACIA) and implementing circular buffered serial interrupts in my design. I will need at least three serial ports for this system: one for the ACIA, one for the connection to the laptop running Stellarium, and one for the MINT code to send data to the ACIA.

The system will receive two pairs of phase-shifted DC pulses, which will be used to track the movement of the telescope. These pulses will be counted and converted into data that is used by the MINT code to convert to astronomy coordinates and ASCII codes. These codes will be uploaded to my laptop running the Stellarium software via a second serial port, allowing me to move the crosshairs on the star map and track celestial objects.

I am concerned about the complexity of reading the four data ports, as slight movement can result in large pulse trains. However, I expect that the final ASCII data update will be small once the pulses have been converted.

I have access to a 12-inch reflector telescope and smaller reflectors, and I am interested in using these telescopes for observation. In the future, I hope to use the MINT code to add stepper or DC motors to track objects, add a joystick, and other additional features.

It is not clear what I mean by the "?" symbol reading a serial port or how to implement a second bitbang serial port. It would be helpful to have more context or clarification on this part of the discussion.

I always intended to add buffered serial interrupts to the MINT code, and the first version was designed to run on a basic TEC-1 system with 2k of memory. I have completed the buffered serial interrupt code, but it has not yet been incorporated into the MINT code. It may be necessary to increase the size of the MINT code to handle both the APU and serial buffered communications. I will leave the implementation of these features to John.

## 1.2.2019 
chat Peter Forth:
I am interested in using the Planetarium software and the NodeMCU ESP8266 for an astronomy project. I am a member of the Win32forth group, which includes astronomers such as Michel, Iruata Souza, and Roland Herrera. Michel Jean, a professor from Canada, has started his own version of Stellarium on ForthWin.

I own an Arduino Mega2560, which I have used to control a Mearm robot and other projects. I believe it would be easy to use this device to control a stepper motor drive for a 2-axis telescope mount.

There are many people in the group who are interested in astronomy and creating graphs related to celestial objects. I am excited to work on this project and learn more about astronomy and the use of technology in this field.