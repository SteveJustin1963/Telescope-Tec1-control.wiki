# DIY Equatorial Platform for Dobsonian Telescopes: A Sydney & NSW Guide

## Introduction

If you're an amateur astronomer in Sydney or the broader NSW area with a Dobsonian telescope on a friction-driven alt-azimuth mount, you've likely experienced the frustration of manually tracking celestial objects. At high magnifications, stars drift out of view quickly due to Earth's rotation, making extended visual observing or astrophotography challenging. An equatorial (EQ) platform solves this by converting your alt-az mount into a single-axis tracking system aligned with the Earth's rotational axis—specifically the South Celestial Pole (SCP) for us in the Southern Hemisphere.

This DIY guide is tailored for Sydney (latitude ~33.87°S, longitude ~151.21°E) and NSW observers. It builds on proven designs from global resources but incorporates local sourcing, southern sky specifics, and tips for urban light pollution. The result: a low-cost (~AUD 150-300), motorized platform for ~1-hour sidereal tracking sessions, ideal for your existing Dobsonian (e.g., 8-12" models common in Australia like Sky-Watcher or GSO rebrands).

**Why EQ over Alt-Az for Tracking?**
- **Single-Axis Simplicity**: Only the Right Ascension (RA) axis needs constant motion at sidereal rate (~15 arcseconds/second).
- **No Field Rotation**: Essential for astrophotography—stars stay pinpoint without trailing or image rotation.
- **Easier High-Power Viewing**: Keeps objects centered for relaxed observing of planets like Jupiter or deep-sky objects (DSOs) like the Orion Nebula.

For Sydney's Bortle 6-8 skies, this upgrade shines for visual use and short-exposure imaging (15-60s subs). Test under darker NSW skies (e.g., Blue Mountains) for longer sessions.

## Advantages

- **Low Cost**: Uses hobbyist electronics and hardware store materials—far cheaper than commercial kits (AUD 1,000+).
- **Simplicity**: Constant-speed motor on one axis post-alignment; no complex dual-axis coding.
- **No Field Rotation**: Perfect for stacking exposures of faint DSOs like the Lagoon Nebula (visible from Sydney suburbs).
- **Portability**: Adds minimal height/weight; fits in a car for NSW star parties.
- **Sydney-Specific Perk**: Counters urban drift rates, extending usable time before nudge.

## Tools and Materials

### Tools (Basic Woodworking/Electronics Setup)
- Jigsaw or bandsaw (for curved arcs).
- Drill with bits (1/4" to 1/2" for bearings/pivots).
- Screwdriver set, clamps, sandpaper.
- Soldering iron (for motor wiring).
- Multimeter (for testing).
- Safety gear: Gloves, goggles, dust mask.

### Materials (Sourced Locally)
Aim for marine-grade plywood to withstand Sydney's humidity. Total cost: AUD 150-250.

| Category | Item | Quantity | Notes/Sourcing (Sydney/NSW) |
|----------|------|----------|-----------------------------|
| **Wood** | 18mm Baltic birch plywood (600x600mm sheets) | 2 sheets | Bunnings Warehouse (e.g., Rockdale or Parramatta stores); ~AUD 40/sheet. |
| **Bearings/Pivots** | Skateboard bearings (608ZZ, 22mm OD) | 10-12 | Inline Warehouse (online, ships to Sydney) or Bunnings; ~AUD 20/pack. |
| | Lazy Susan bearings (optional for stability) | 1 | Bunnings; ~AUD 15. |
| **Drive System** | 4-6 RPM DC gear motor (12V) | 1 | Jaycar Electronics (stores in Chatswood, Alexandria); ~AUD 20. |
| | Worm gear wheel (72-tooth, 3/4" bore) | 1 | Online via eBay AU or RS Components (Sydney branch); ~AUD 15. |
| | Threaded rod (M8 x 300mm for worm) | 1 | Bunnings; ~AUD 5. |
| **Electronics** | PWM speed controller (for sidereal fine-tune) | 1 | Jaycar; ~AUD 10. |
| | 12V battery pack or power bank (with leads) | 1 | Jaycar or Officeworks; ~AUD 20. |
| | Wires, connectors, switch | Assorted | Jaycar; ~AUD 10. |
| **Misc** | Screws/bolts (M5-M8), wood glue, epoxy | Assorted | Bunnings; ~AUD 10. |
| | Hockey pucks or rubber feet (for damping) | 3-4 | Rebel Sport (online) or repurpose; ~AUD 5. |

**Pro Tip**: For a 10" Dob (common in NSW, e.g., from Bintel), scale platform to ~450mm diameter. Weigh your scope/mount (~20-30kg total) to ensure stability.

## Step-by-Step Build Guide

Based on reliable designs (e.g., BBC Sky at Night, Instructables, Cloudy Nights), adapted for Southern Hemisphere. Build time: 10-15 hours over a weekend. Work in a garage—Sydney's November weather is mild but humid.

### Step 1: Design and Calculations (1 hour)
- **Latitude Adjustment**: For Sydney/NSW (33-34°S), the platform's pivot angle (β) is your latitude. Use this formula for arc radius:
  - North radius (Rn) = Sidereal drive circumference / (360° * motor RPM).
  - Example: 4 RPM motor → Rn ≈ 610mm for 1-hour arc (adjust for your lat).
- **Center of Gravity (CoG)**: Balance scope + mount on a dowel; mark CoG height (H_cm). Platform pivot = H_cm * tan(latitude).
  - For 10" Dob: H_cm ≈ 800mm → Southern pivot offset ~500mm north of CoG projection.
- **Software Aid**: Use Reiner Vogel's EQ platform calculator (online, free) with lat=33.87°S. Print templates for arcs.

### Step 2: Cut the Base and Top Plates (2-3 hours)
- Cut two 450-500mm diameter circles from plywood (jigsaw + jig for accuracy).
- Base: Extend north by 200mm for motor mount.
- Top: Cut 120-140° arc (for ~1-hour tracking) with radius Rn. South end: Straight pivot rocker (angle = latitude).
- Sand edges smooth. Glue/laminate for strength.

### Step 3: Assemble the Bearings and Pivots (3-4 hours)
- **Southern Pivot**: Drill hole for 5/16" threaded rod (polar axis). Mount rocker on base with bearings; angle to 33.87°S (use protractor).
- **Northern Drive**: Install 4-6 bearings on curved arc tracks. Central rod driven by motor.
- Add 3 hockey pucks under top plate for damping vibrations (key for Sydney's windy nights).

### Step 4: Install the Motor Drive (2-3 hours)
- Mount DC motor to base extension.
- Attach worm rod to motor shaft; mesh with 72-tooth gear on northern pivot rod (gear ratio ~1:72 for sidereal slowdown).
- Wire: Solder motor to PWM controller + switch. Connect to 12V battery.
- Test: Power on; adjust PWM to ~0.004°/second (sidereal rate). Use a stopwatch and star trail app to verify.

### Step 5: Final Assembly and Testing (1-2 hours)
- Epoxy bearings; screw down motor housing.
- Place Dob base on top; secure with Velcro straps (non-permanent).
- Indoor test: Level platform; simulate rotation.

**Technical Notes**:
- **Precision**: Aim for <1 arcmin/hour error. DC motors drift slightly—fine-tune PWM seasonally (Sydney's temp swings affect batteries).
- **Load Capacity**: Supports 30-50kg; for heavier Dobs, add counterweights.
- **Safety**: Ground wires to prevent shorts; use weatherproof enclosure for outdoor use.

## Polar Alignment Procedure (Southern Hemisphere, Sydney-Specific)

Accurate alignment to SCP is crucial—poor setup causes drift. Sydney's longitude affects clock time for SCP stars. Do this at dusk; takes 15-30 mins.

### Quick Setup (Visual Observing)
1. Level platform on flat ground (use built-in spirit level).
2. Set latitude scale to 33.87°S (Sydney central; adjust +0.5° for northern NSW beaches, -0.5° for southern like Wollongong).
3. Point southern pivot due south (use phone compass; magnetic declination ~+12°E in Sydney—subtract from reading).
4. Roughly align RA axis to SCP using Southern Cross: Extend pointers to imaginary point 4.5x Cross width south.

### Drift Alignment (For Astrophotography, 20-30 mins)
1. Center a circumpolar star (e.g., Sigma Octantis, mag 5.5, near SCP) at high power.
2. Time drift: If star drifts south, polar axis is east of SCP—loosen azimuth bolts, nudge west.
3. Repeat for east/west; refine altitude if north/south drift.
- **Sydney Tip**: Use apps like Polar Finder AR (iOS/Android) with GPS for exact SCP coords. At 151.21°E, sidereal time = UT + 10h 5m.

**Resources**: MPAS.asn.au quick guide; Optics Central southern tutorial.

## Usage and Maintenance

- **Setup Time**: 10 mins post-build. Place on stable surface; align; start motor.
- **Tracking Duration**: ~60 mins before reset (nudge platform back).
- **Astrophotography**: Use for unguided 30-60s exposures on DSLR (e.g., Canon EOS via T-ring from Bintel). Stack in DSS software.
- **Maintenance**: Oil bearings yearly; check wiring for corrosion (NSW salt air). Store flat to avoid warping.
- **Troubleshooting**:
  - Jittery tracking? Tighten gears; reduce PWM speed.
  - Overruns? Add limit switch (reed switch + magnet, ~AUD 5 from Jaycar).
  - Battery drain? Use solar charger for field trips.

## Local Resources in Sydney & NSW

### Astronomy Suppliers
- **Bintel (Glebe, Sydney)**: Telescopes, motors, plywood alternatives. 84 Wentworth Park Rd; (02) 9518 7255.
- **Optics Central (Auburn, Sydney)**: Dob parts, bearings. 1/23-25 Frances St; click & collect.
- **Testar Australia (Seven Hills, Sydney)**: Advanced electronics (stepper upgrades). 1/6 Bessemer St.
- **Jaycar Electronics (Multiple: Chatswood, Miranda)**: Motors/controllers.
- **Bunnings (Statewide)**: Wood, hardware.

### Observing Sites
Escape Sydney's light pollution (Bortle 8) for best results:

| Site | Location | Why Good for EQ Platform | Access |
|------|----------|---------------------------|--------|
| **Blue Mountains (e.g., Blackheath)** | 1hr west of Sydney | Bortle 4; stable air for alignment. | Free; WSAAAG events. |
| **Bowen Mountain Observatory** | 1hr NW (near Richmond) | ASNSW site; 40cm Dob demos. Saturdays near Last Quarter Moon. | Donation; book via ASNSW. |
| **Centennial Park** | Inner Sydney | Urban backup; clear southern horizon. | Free; Sydney City Skywatchers meetups. |
| **Hunter Valley (Cessnock)** | 2hr north | Darker skies for DSOs. | Public star parties via HVAS. |
| **Royal National Park** | 45min south | Coastal views; minimal obstruction. | Free; check NPWS for fires. |

**Events**: Join Astronomical Society of NSW (ASNSW) or Western Sydney Amateur Astronomy Group (WSAAAG) for hands-on help. IceInSpace forums for local DIY shares.

### Online Guides & Videos
- BBC Sky at Night: [Build Guide](https://www.skyatnightmagazine.com/advice/build-a-dobsonian-equatorial-platform)
- Instructables: [Northern Adaptable Steps](https://www.instructables.com/Equatorial-Platform-for-the-North/) (flip for south)
- IceInSpace: [Australian DIY Thread](https://www.iceinspace.com.au/forum/showthread.php?t=156184)
- YouTube: "Astral Fields" Dob tracking; Reddit r/telescopes builds.

## Other Options (If DIY Isn't for You)

- **Commercial Kits**: Geoptik Eartha Wedge (~AUD 800 from Testar); or Sky-Watcher upgrades.
- **Sell & Upgrade**: Trade your Dob on Gumtree Sydney for a used EQ (e.g., HEQ5 mount, ~AUD 500).
- **Advanced DIY**: Raspberry Pi dual-axis for full Go-To (requires Python coding; see Cloudy Nights).

## Conclusion

This EQ platform transforms your Sydney Dob into a tracking powerhouse, blending DIY fun with serious astronomy. Start small—build, align, observe the Southern Cross from your backyard. Questions? Post on IceInSpace or ASNSW forums. Clear skies! 🌌

*Last Updated: November 14, 2025. Weather-dependent; check BOM for Sydney forecasts.*



- https://www.instructables.com/Equatorial-Platform-for-the-North/

<img width="475" height="510" alt="image" src="https://github.com/user-attachments/assets/5855a169-19aa-4439-acfe-6d038fe0a9a7" />

<img width="631" height="354" alt="image" src="https://github.com/user-attachments/assets/5716137a-289f-44da-9085-54b1ec8c9f16" />

<img width="483" height="824" alt="image" src="https://github.com/user-attachments/assets/037fd84a-57f6-4250-a458-c351a0036b9b" />

<img width="720" height="540" alt="image" src="https://github.com/user-attachments/assets/06d4821a-840c-4076-acb8-ec5922a0e6ed" />

<img width="1080" height="809" alt="image" src="https://github.com/user-attachments/assets/e3372c0c-e016-4cf9-8941-599170e9a5e9" />

<img width="685" height="800" alt="image" src="https://github.com/user-attachments/assets/66c13e03-49b0-4c93-88a9-a302b28dcc2a" />

<img width="400" height="440" alt="image" src="https://github.com/user-attachments/assets/8d8a4de5-535c-4239-a907-987245994e1e" />

<img width="400" height="326" alt="image" src="https://github.com/user-attachments/assets/9b1cdff7-ee93-4780-b78b-f49a3dd9a3d5" />

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/c1eee2a3-1c3c-491a-830c-b27b35fe2f9e" />

<img width="600" height="205" alt="image" src="https://github.com/user-attachments/assets/79291ada-700f-46bb-bb30-e7b228207a8c" />

<img width="636" height="411" alt="image" src="https://github.com/user-attachments/assets/918352c3-c6cd-44d5-93a2-4b230999a726" />

<img width="540" height="700" alt="image" src="https://github.com/user-attachments/assets/8ccc07bf-51f1-4372-9cd8-5af0b0c0c6b0" />

<img width="400" height="343" alt="image" src="https://github.com/user-attachments/assets/376f35a2-3219-49d0-a5cb-5210777dd86c" />

<img width="800" height="782" alt="image" src="https://github.com/user-attachments/assets/924bfa71-e753-419e-a2c0-dcfc4d579fbd" />

<img width="576" height="768" alt="image" src="https://github.com/user-attachments/assets/3ba53180-a4af-407b-975a-b0421a241cf4" />


