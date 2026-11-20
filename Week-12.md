## **Physical** **Security**

* Why do we need physical security? Network security is only as secure as its physical security, both are equally important in cybersecurity. Although it may be easy to overlook, physical security impacts all aspects of the CIA triad.

### Physical Threats

1. Natural/Environmental Threats: floods, earthquakes, storms, fire, snow, extreme temps, etc.
2. Supply System Threats: power, comms, water, gas, etc.
3. Man-Made Threats: unauthorized access, disgruntled employees, accidents, vandalism, fraud, theft, etc.

### Physical Security Programs
1. Prevention/Deterrence (fences, security guards, signs, etc.)
2. Delays/Reduction (layers of defense, locks, barriers, etc.)
3. Detection (alarms, detectors, CCTV, etc.)
4. Assessment (response time, damage  level, etc.)
5. Procedures (fire suppression, emergency processes, law enforcement, SME consultants, etc.)

### How to Measure the Metrics
* Number of successful and unsuccessful crimes/disruptions
* Time between detection, assessment, and recovery
* Number of false positives and false negative alerts
* Time to defeat a control
* Business impact and Financial Loss

### Physical Security Implementations
* Crime Prevention Through Environmental Design (CPTED)(passive): Environment reduces behaviour (Examples: low hedges to allow visibility, windows looking at the parking lot, outdoor benches/furniture, clear lines of sight)
 * Different from Target Hardening(active): meant to deny access through barriers
 1. Natural Access Control: security zones
 2. Natural Surveillance: benches encouraging people to watch for activity
 3. Natural Reinforcement: garden/hedges that naturally block paths

### Construction Considerations
* Fire & Safety: 
1. General Construction: light vs. heavy frames, incombustible (steel) vs. fire-resistant (rebar in concrete), block and/or absorb sound and electric emissions.
2. Doors: hollow vs. solid-core, hinge and strike plates, mantraps, fail-safe vs. fail-secure
3. Windows: standard vs. tempered, acrylic, embedded wires, laminated
* Uninterruptible Power
1. Online: constantly charges and uses batteries 24/7 (quicker than standby)
2. Standby: charges batteries, but they are not used until a power outage
* Electric Power Terms:
1. Quick Terms
 * Ground + Noise
 * Clean Power: uses voltage regulators and line conditioners
 * EMI: motors, cable placement, elevators, fluorescent lights
2. Power Fluctuations
 * Power Excess: spike(brief) vs. surge(longer)
 * Clean Power: fault(momentary) vs. blackout(complete loss)
 * Degradation: sag/dip(brief reduction in voltage), brownout(sustained intentional reduction)
* Fire Alarms & Extinguishers
1. Types of fires and their suppression methods: THIS MATTERS!
 * A: Common
 * B: Liquid(fuels)
 * C: Electrical
 * D: Metals and Minerals
 * K: Commercial Kitchen
2. Types of Detectors
 * Smoke Activated Alarm (Photoelectric)
 * Heat-Activated Alarm
 * Pre-Defined Temperature Sensors (more sensitive == more false positives)
* Sprinklers
1. Wet Pipe: pipes always contain water
2. Dry Pipe: do not contain water until pressure in pipes is reduced
3. Pre-Action: water not released immediately
4. Deluge: wide heads to release large volumes of water
### Locks: devices used to delay...
* Types
1. Mechanical
 * Warded: basic padlock, easiest to pick
 * Tumbler: more parts(pin uses cylinders, pins and springs; wafer uses flat wafers in place of pins
2. Combination 
3. Programmable
 * Delay
 * Override
 * Master Keying
 * Hostage Alarm
* Administrative Responsibilities: manage and log key ownership (especially master and sub-master keys)
* Circumventing Locks
1. Tension Wrench: provides tension to the cylinder
2. Raking: lock pick pushed in the back of the lock, then slid out with upward pressure
3. Lock Bumping: bump key forces pins open
### Personnel Access Controls
* Common Types: ID Badge, Password and PINs, Smart Cards, Biometric
* Biometrics: can be faulty, so best as a multifactor approach
1. Biometric Authentication: can be expensive but useful (voice recognition, signature patterns, body scans like fingerprint/facial/eye/voice)
2. Biometric Implementation: a good biometric is unique, repeatable, accessible, universal, and acceptable.
### Fences for Security
1. Height Matters
 * 3-4 ft: deters casual trespasser
 * 6-7 ft: too high to climb easily
 * 8+ ft: deters most folks
2. Tops tilted in vs. out
3. Types of Gates:
 * Class I: Residential
 * Class II: Commercial usage; general public access
 * Class III: Industrial; limited access is expected
 * Class IV: Restricted access
### Lights
* Brighter areas are better for security. Make lights overlap to brighten entire area. Direct light towards high traffic areas that security personnel will be able to see. 
### Surveillance
1. CCTVs
 * Cameras use Charged-Coupled Devices (CCD) which convert light into electric signal used for screens and recording devices. (Depth of Field: portion of area in focus on monitor size of lens + size of lens opening + object distance)
 * CCTV Irises: controls amount of light (manual vs. auto)
 * CCTV Cameras: fixed mount vs. Pan-Tilt-Zoom (PTZ)
### Intrusion Detection System (IDS)
* Detects changes in light, sound, vibrations, motion, temperature, RF
1. Electro-Mechanical Systems: change or break in a circuit (windows, pressure mats)
2. Volumetric Systems: more sensitive to environmental changes (photometric: changes in light beams, passive IR: heat waves, accoustical, vibration, wave-pattern: micro, ultrasonic, low frequency, proximity: magnetic fields)

* [Physical Vuln Lab](https://docs.google.com/document/d/1_UlXDJTNCwP8mYWOe09oKgMrbM-HRpdvvhYbg1fgyU4/edit?usp=drive_link)
* [Physical Security with Deviant](https://docs.google.com/document/d/1t1rYWAMZan4phDWhSKsoUqDa06XRCtjPwUsdxIlRl5w/edit?usp=drive_link)