# IT Support Ticket Template

## Ticket ID:
Case-01

---

## Issue Summary
Newly built PC failed to POST on first boot. System powered on (fans and LEDs active), but there was no display output and no POST beep feedback. No motherboard speaker was installed, limiting diagnostic feedback.

---

## Symptoms
- System powers on (fans spin, LEDs light up)
- No display output on monitor
- No BIOS/POST screen visible
- No POST beep or diagnostic audio
- No onboard or case speaker installed for error codes

---

## Initial Assessment
Verified that the system was receiving power and that core components were installed correctly. Focused on isolating potential first-boot issues such as RAM seating, GPU initialization, or power delivery problems. Noted lack of POST speaker significantly limited direct error diagnosis.

---

## Troubleshooting Steps
1. Performed breadboarding (removed system from case to eliminate grounding or short issues)
2. Reduced system to minimum boot configuration (CPU, 1 RAM stick, GPU, PSU)
3. Reseated and tested RAM in different slots using single-stick configuration
4. Verified all power connections (24-pin ATX, CPU EPS, GPU power)
5. Reseated GPU and checked display output connections
6. Attempted boot after each hardware adjustment and configuration change

---

## Tools Used
- Manual hardware inspection
- Breadboarding (bare-metal boot testing)
- BIOS/POST observation (no debug speaker available)
- Physical component reseating and isolation testing

---

## Root Cause
Exact POST failure cause could not be directly identified due to absence of POST speaker or onboard debug indicators. Likely causes included RAM seating/configuration, GPU initialization issues, or initial hardware handshake failure during first boot.

---

## Resolution
System was successfully brought to a working state after iterative hardware isolation, reseating components, and verifying power delivery. After reassembly and validation, the system achieved successful POST and booted into BIOS.

---

## Final Status
Resolved

---

## Notes
- Lack of POST speaker significantly reduced diagnostic visibility
- Breadboarding is essential for first-boot troubleshooting in new builds
- First boot failures are commonly caused by seating/power configuration rather than defective parts
- Future builds should always include a POST speaker or debug-capable motherboard for faster diagnosis