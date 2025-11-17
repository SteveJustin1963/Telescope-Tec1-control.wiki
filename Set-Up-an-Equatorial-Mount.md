# How to Set Up an Equatorial Mount (Southern Hemisphere)

**Goal**: Align the mount's polar axis to the South Celestial Pole (SCP) for tracking stars with one axis. Near-enough alignment (±2°) is fine for visual observing.

---

## Prerequisites
- Equatorial mount + tripod
- Compass (or phone app with true south option)
- Spirit level (or phone app)
- Phone with declinometer (optional for precise altitude)
- Know your latitude (Google or GPS)

### Australian Capital Latitudes (South)
| City       | Latitude |
|------------|----------|
| Melbourne  | 37.7°    |
| Sydney     | 33.9°    |
| Brisbane   | 27.5°    |
| Adelaide   | 34.9°    |
| Perth      | 32.0°    |
| Canberra   | 35.3°    |
| Darwin     | 12.5°    |

---

## Step 1: Choose & Prep Location
- Pick a spot with clear southern view (avoid trees).
- **Tip**: Use the same spot every time for faster future setups.

---

## Step 2: Orient Mount (Azimuth – Left/Right)

1. **Face true south**:
   - Stand several paces **north** of the tripod.
   - Use compass to find **true south** (not magnetic).
     - Melbourne: ~168° (180° – 12° declination).
     - Google local magnetic declination.

2. **Align polar axis**:
   - Look over compass toward tripod.
   - Rotate mount so **polar axis points due south** (directly above south horizon).
   - Get help if possible.

3. **Level the mount**:
   - Use spirit level on base.
   - Adjust tripod legs (don’t rotate mount).

> **Result**: Polar axis points south, but altitude unknown.

---

## Step 3: Set Altitude (Up/Down)

Set polar axis angle = **your latitude**.

### Option A: Use Mount’s Altitude Scale (Easiest)
- Adjust using scale on mount.
- Ensure mount is level first.

### Option B: Use Phone Declinometer (More Accurate)
1. Calibrate phone on known level surface.
2. Hold phone against part **parallel to polar axis**.
3. Adjust until angle = your latitude.

### How to Adjust
- Use **two altitude bolts**:
  - Loosen one, tighten the other.
  - **Don’t force** – back off one before tightening.

---

## Step 4: Attach Telescope
- Mount scope if not already attached.
- Balance with counterweights.

---

## You’re Aligned!
- At night: Center target (e.g., Pleiades).
- Track using **only the polar axis (RA)**.
- Minor declination tweaks needed based on alignment accuracy.

---

## Quick Setup Next Time (Same Location)
- **Leave altitude set**.
- **Keep leg lengths fixed** (no re-leveling).
- **Mark a south landmark** (fence post, etc.).
- **Use pavers** for permanent spot.

---

## Pro Tips
- Some tripods have “N” leg → **point south** in Southern Hemisphere.
- Don’t align at night — do it before sunset.
- Near the pole? Axes behave weirdly — visualize RA position.
- Use **Sigma Octantis** (dim pole star) with binoculars for precision (advanced).

---

## Further Reading
- [Astronomical Society of South Australia – Polar Alignment](https://www.assa.org.au/)
- Next: Using catalog coordinates to find comets/planets.

---

*By Bill, Optics Central | For visual astronomy — precision to arcseconds is for astrophotography.*



/////

# Finding True South in Sydney

**True south** = geographic South Pole direction  
**Magnetic south** = where compass points (Earth’s magnetic field)

In **Sydney**, **magnetic declination ≈ 12.5° east**  
→ **True south is 12.5° east of magnetic south**

---

## Method 1: Using a Magnetic Compass

1. **Find magnetic south**  
   → Compass needle points to **180°**

2. **Adjust for declination**  
   → Subtract 12.5° (since declination is **east**)  
   → **True south = 180° – 12.5° = 167.5°**

3. **Align your mount**  
   → Rotate so polar axis points to **167.5°** on compass

> **Tip**: Stand north of tripod, sight over compass toward mount.

---

## Method 2: Shadow Stick (Solar Noon) – Most Accurate

1. **Find local solar noon**  
   → Use [timeanddate.com](https://www.timeanddate.com/sun/australia/sydney) or app  
   → Example: ~1:00 PM AEDT (varies by date)

2. **Set up stick**  
   → Vertical stick or plumb line on flat ground  
   → Mark center base point

3. **Mark shortest shadow**  
   → Watch shadow as noon approaches  
   → At **exact solar noon**, mark **tip of shadow**

4. **Draw the line**  
   → Line from **base → shadow tip** = **true south**  
   → Opposite direction = **true north**

---

## Why the Difference?

| **True South**       | **Magnetic South**          |
|-----------------------|-----------------------------|
| Points to geographic South Pole | Points to Earth’s magnetic field |
| Fixed (geographic)    | Varies by location & time   |
| Needed for polar alignment | Compass default             |

**Declination changes slowly** — check current value at:  
[geomag.nrcan.gc.ca](https://geomag.nrcan.gc.ca/calc/mdcal-en.php)

---

**For equatorial mount setup**: Use **true south (167.5° in Sydney)** to align polar axis.



# Drift alignment
When you see arcing in a 30-second exposure with an equatorial mount, it means your
polar axis is not perfectly aligned with the North/South Celestial Pole (NCP/SCP). The direction of the star trails in your image (specifically their drift in Declination, or North-South) can be used to determine exactly which way to adjust your mount's altitude and azimuth. 

This fine-tuning process is often referred to as drift alignment, which can be done visually with an eyepiece reticle, or more precisely with a camera and guiding software.

## Using Star Arcs to Fine-Tune Alignment (Drift Alignment Method)

The goal is to adjust your mount so that a star placed on the celestial equator does not drift north or south in your camera's field of view over several minutes.

### Step 1: Set Up for Measurement

Target Star: Point your telescope at a moderately bright star located near the celestial equator (Declination around 0°) and close to the meridian (the North-South line passing directly overhead).

Camera View: With your camera connected, take 30-second exposures and examine the resulting star arcs or streaks. Ensure your mount's tracking is on. 

### Step 2: Correct Azimuth (East/West Error)
Observe the direction the star is drifting in Declination (up/North or down/South) across successive exposures:

If the star drifts South (in the Northern Hemisphere): Your polar axis is pointing too far East. Adjust the mount's azimuth (horizontal) control to move it slightly West.

If the star drifts North (in the Northern Hemisphere): Your polar axis is pointing too far West. Adjust the mount's azimuth control to move it slightly East.

(For Southern Hemisphere users, reverse the North/South and East/West directions for these steps). 

Make small adjustments and repeat the exposure process, checking if the drift has lessened. Continue adjusting until there is no perceptible North-South drift for several minutes. 
