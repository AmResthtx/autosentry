# Ford Official Documentation on 1999–2003 Super Duty 7.3L Battery Cables / Charging-Starting Wiring

Research note on method: This session could only use web search result summaries. Direct page fetches failed because the session's network settings did not allow www.ford-trucks.com, workshop-manuals.com or www.ford.com. As a result:
- I could not read any primary Ford EVTM, Workshop Manual, Body Builder Layout Book or TSB page directly.
- Most findings below are forum or third-party paraphrases taken from search snippets, and are labeled as such.
- No Ford document I found gives battery cable lengths.

## 1. Does the owner's manual contain cable length data?

### Takeaway
Nothing I found suggests it does. The 1999–2003 Super Duty Owner Guide pages I found cover only jump-starting and battery care, and they send diesel owners to a separate 7.3L Diesel Supplement for jump-start procedures. No cable lengths, gauges or torque values appeared in any owner-guide excerpt I found.

### Cited Findings
- The 2002 F-250 Owner Guide (Roadside Emergencies / jump-start section) says "Use only a 12-volt supply to start your vehicle" and warns not to disconnect the battery of the disabled vehicle, because this could damage the electrical system. — [ManualOwl 2002 F250 Owner Guide p.175](https://www.manualowl.com/am/Ford/2002-F250/Manual/1989?page=175); [ManualsLib 2002 F-250 p.175](https://www.manualslib.com/manual/52999/Ford-2002-F-250.html?page=175)
- A Ford owner-guide page sends readers to the separate "7.3L Diesel Engine Owner's Guide Supplement" for jump-starting a diesel light truck. — [ManualOwl 2002 F250 Owner Guide p.176](https://www.manualowl.com/am/Ford/2002-F250/Manual/1989?page=176)
- The 2003 F-250 owner guide jump-start page talks about keeping cables clear of fan blades, belts and moving parts of "both engines" (booster and disabled vehicle). It does not describe the factory cables. — [ManualOwl 2003 F250 Owner Guide p.194](https://www.manualowl.com/am/Ford/2003-F250/Manual/2090?page=194)
- 6.0L overlap: the 2004 F-250 Diesel Supplement says F-Super Duty and Excursion trucks with the 6.0L diesel "can be jump started using the same procedure as a gasoline engine." — [ManualOwl 2004 F250 Diesel Supplement p.24](https://www.manualowl.com/am/Ford/2004-F250/Manual/2210?page=24)
- A search-tool summary of torque-spec results said that "the owner guide itself typically doesn't list cable torque." This is the tool's own summary, not a Ford statement. — (WebSearch summary; no primary page)

### Inferences
- Owner Guides and Diesel Supplements are written for consumers (jump-starting, battery care). Ford puts cable dimensions in parts catalogs and engineering drawings, not owner literature. Saying "the owner's manual has no length data" fits every excerpt I found, but I did not read each manual cover to cover.

### Gaps
- I could not retrieve the full 1999–2003 7.3L Diesel Engine Owner's Guide Supplement. Its battery and jump-start section probably covers the two-battery layout, but I could not confirm its wording.

## 2. EVTM / Wiring Diagrams: circuits, gauges, fusible links, fuses on the battery cable assembly

### Takeaway
I could not reach a primary EVTM page. Forum sources consistently describe this layout: the dual-battery positive harness feeds the starter relay (solenoid) on the passenger inner fender. The alternator output and the power-distribution feeds leave that relay through pairs of 12-gauge fusible links (described as grey) that are spliced into heavier wire. The EVTM marks the fused power-supply leads as BK/OG (black with orange stripe). Cable gauges from forum measurement are 1 AWG for the main ground and battery-to-battery cables and about 6 AWG for the small passenger-side ground. I found no source for exact Ford circuit numbers or for a mega/maxi fuse rating on the battery cable assembly.

### Cited Findings
- **Alternator fusible links (forum):** a 2001 owner describes the alternator circuit as "a pair of 12 gauge fusible links" at the fender-mounted starter solenoid, with "two fusible links per alternator, and two fusible links to the electrical center." Another describes the alternator feed as a pair of 12-gauge fusible wires that run about 4–6 inches into the loom and are then spliced into 6-gauge wire for the rest of the run to the alternator. — [ford-trucks.com: Charging System Fusible Links – where are they?](https://www.ford-trucks.com/forums/681517-charging-system-fusible-links-where-are-they-2.html); [ford-trucks.com: alternator fuse link](https://www.ford-trucks.com/forums/1481457-alternator-fuse-link.html) (search snippets; pages could not be opened)
- **EVTM color code (forum reading of EVTM):** an EVTM-based reply points to "BK-O" circuits, meaning black/orange-stripe power supply leads "fused with twin 12 gauge fusible links." — [ford-trucks.com thread (search snippet)](https://www.ford-trucks.com/forums/453971-fusable-link.html)
- **Location:** the alternator fusible links are on the hot-at-all-times side of the starter relay on the passenger inner fender. — [ford-trucks.com: fusable link failure](https://www.ford-trucks.com/forums/1762597-fusable-link-failure.html). Per the forum, the alternator feeds the start relay, which then feeds the batteries. — [ford-trucks.com: fusible link glow plug](https://www.ford-trucks.com/forums/1689403-fusible-link-glow-plug.html)
- **Link color:** at the starter relay, the main feed "turns to 2 grey smaller fusible links." — [ford-trucks.com: fuselinks](https://www.ford-trucks.com/forums/812321-fuselinks.html) (search snippet; the gauge is not stated in that post)
- **Cable gauges (forum measurement, not EVTM):** the large ground and battery-to-battery cables are 1 gauge, and the small passenger-side battery ground is about 6 gauge. — [ford-trucks.com: battery cable gauges](https://www.ford-trucks.com/forums/1481158-battery-cable-gauges.html)
- **Failure mode involving the fused alternator wire:** a melted alternator connector was traced to a bad connection on the alternator-to-solenoid wire, which contains a fusible link. — [ford-trucks.com: alternator wire](https://www.ford-trucks.com/forums/1741032-alternator-wire.html). A blown link can leave the alternator testing good while the batteries never charge. — [ford-trucks.com: help alternator batteries relay](https://www.ford-trucks.com/forums/1375614-help-alternator-batteries-relay.html)
- **EVTM availability:** a 2002 Super Duty wiring diagram document is posted on Scribd. The snippet shows the color-code legend (BK, OG, etc.) but not the charging-circuit page. — [Scribd: 2002 Wiring Super Duty Series](https://www.scribd.com/doc/275934735/2002-Wiring-Super-Duty-Series)
- **Ford/Motorcraft cable part numbers (parts catalog, not EVTM):**
  - Ford.com lists "Starter Cable Battery – 7.3L," SKU WC95681 / 2C3Z-14300-CA, described as one that "connects dual batteries." — [Ford.com product page](https://www.ford.com/product/starter-cable-p4000076043) (search snippet)
  - F81Z-14300-CA is listed as "Cable Assembly – Battery To Battery," discontinued, fitting 1999 F-250SD–F-550 7.3L. — [FordPartsGiant](https://www.fordpartsgiant.com/parts/ford-cable-asy-battery_f81z-14300-ca.html)
  - A forum post quotes Motorcraft positive cable 14300 (WC-9329-D) for "7.3L diesel, w/single alternator," which "includes RH & LH positive battery post clamps." The same post says there are "four or five versions" depending on build date. — [ford-trucks.com: positive battery cable replacement](https://www.ford-trucks.com/forums/1457099-positive-battery-cable-replacement.html)

### Inferences
- Background knowledge, not verified in this session: Ford's standard fusible-link color code makes 12-gauge links grey. That fits the forum reports of "grey" links at the relay and "twin 12 gauge" links. Treat it as consistent background only.
- Several part numbers exist (single vs. dual alternator, build-date splits). The Ford positive harness for 1999–2003 is not one part, so any cable length data would depend on the part number and configuration.
- 6.0L (2003.5–2007): no source in this session described its battery-cable fusing. The overlap therefore stays unverified, apart from the jump-start note in Section 1.

### Gaps
- I found no source for the Ford circuit numbers on the battery cable / charging circuits (for example, the B+ alternator output or the starter relay feed). I searched "circuit 38 BK/OG" and found no confirmation.
- I found no source for any mega/maxi fuse rating on the battery cable assembly, and no 1999–2003 EVTM page saying whether one exists. The forum consistently describes fusible links rather than a mega fuse.
- Gauges of the main positive cables (battery-to-relay, relay-to-starter) are not confirmed from any Ford document.
- A primary EVTM page would be needed to confirm all of the above. Sources: the Scribd 2002 EVTM, the Helm Inc. printed EVTM, or Motorcraft Service.

## 3. Body Builder's Layout Book: battery cable or battery location dimensions

### Takeaway
I found no battery cable or battery location dimensions in any Ford Body Builder resource I could reach. Ford's 1999–2003 Body Builders Layout Books exist (archived under Ford's truck BBAS site), but the excerpts I found cover E-Series cutaways and general guidance, not F-Series battery data.

### Cited Findings
- A Ford Truck Body Builder Advisory Service document says that for "Design Recommendations and Second Unit Body Information refer to the 2002 Body Builders Layout Book." — [Ford BBAS document (onemagnify)](https://prod-apis.onemagnify.com/bbas/download/3740611)
- A forum post notes that older Layout Book editions are listed under the 1999–2003 entries on Ford's body builder site, and that members find older years hard to get. — [ford-trucks.com: Body Builders Layout Book download request](https://ford-trucks.com/forums/1156105-body-builders-layout-book-download-request.html)
- The battery location references I found were for the E-Series Super Duty (for example, "Battery II" on the left-hand side), not the F-Series pickup. — [Ford 2002 E-550 Super Duty Cutaway Supplementary Manual](https://manualmachine.com/ford/2002e550superdutycutaway/21322133-supplementary-manual); [automotix 2002 E Super Duty component locations](https://automotix.net/autorepair/diy/2002-ford-e_super_duty-component_location.html)

### Inferences
- Layout Books usually give frame and cab dimensions (CA, AF, frame height) and electrical interface guidance for upfitters, not underhood OEM cable lengths. Do not expect battery cable lengths in them. This is unconfirmed for the 1999–2003 edition.

### Gaps
- I could not open the 1999–2003 Super Duty Layout Book PDFs. Whether they show battery tray positions in drawings is unconfirmed.

## 4. TSBs on 7.3L battery cables (corrosion at junction, fusible link failures)

### Takeaway
I found no Ford TSB specific to 1999–2003 7.3L battery cable corrosion or fusible-link failure. The closest bulletins are about starters or ignition. Owners widely report positive-side corrosion at the terminals and junction, but those reports come from forums, not Ford bulletins.

### Cited Findings
- TrueDelta lists TSB 03-2-05 (published 01/14/04): "No start/repeat starter failure or a sticking/binding ignition lock cylinder, starter staying engaged at start up," which also covers 2003 Super Duty F-Series. This is a starter and ignition bulletin, not a cable bulletin. — [TrueDelta 2001 F-250 SD TSBs](https://www.truedelta.com/Ford-F-250-Super-Duty-tsbs-303,2001)
- CarComplaints lists a 2001 Excursion TSB under "Electrical System: Starter Assembly." Its content was not visible in the snippet. — [CarComplaints 2001 Excursion TSB 14646](https://m.carcomplaints.com/Ford/Excursion/2001/tsbs/tsb-14646.shtml)
- In a thread about the positive battery cable that crosses over the radiator, a forum reply says "the only info I see in the TSB is that the batteries will need charging from an external charger from time to time." No TSB number is given, so this is unverified. — [ford-trucks.com: 7.3 charging starting problems](https://www.ford-trucks.com/forums/1018127-7-3-charging-starting-problems.html)
- Owner reports: a 2002 F-350 had considerable corrosion on all positive-side connections (terminals, alternator cable, starter cable, junction block). — [ford-trucks.com: positive cables corrosion](https://www.ford-trucks.com/forums/1303900-positive-cables-corrosion.html). If corrosion separates the terminal, there is probably corrosion inside the cable 12–18 inches up. — [ford-trucks.com: battery cables](https://www.ford-trucks.com/forums/1683706-battery-cables-7.html)
- Ford's 2023 BJB bulletin (WTSB23-2133) applies to 2020–2022 Super Duty only. It is not relevant here. — [fordservicecontent.com](https://www.fordservicecontent.com/Ford_Content/vdirsnet/TSB/EU/~WTSB23-2133/US/EN/~UEmployee/default.aspx)

### Inferences
- The lack of a cable-corrosion TSB in public aggregators (TrueDelta, CarComplaints) suggests Ford handled 7.3L cable corrosion as ordinary maintenance and parts replacement. This is absence of evidence, not proof.

### Gaps
- I did not search NHTSA's TSB/manufacturer-communications database directly by component. A query of NHTSA by model year (component: Electrical System – Wiring) could confirm or rule this out.

## 5. Factory torque specs: battery terminals, starter and alternator studs

### Takeaway
I found no Ford workshop-manual torque values for 1999–2003 Super Duty battery terminals. The best indirect figure comes from a same-engine (7.3L DI, VIN F) Ford manual reprint: starter relay B+ and enable terminal nuts at 7–9 N·m (62–80 lb-in). Third-party estimates for the battery terminal and positive cable are 6–8 lb-ft. Ford's 7.3L "Godzilla" gas starter instruction sheet is a different engine and must not be used for the Powerstroke.

### Cited Findings
- 1998 Econoline E-350 7.3L diesel (VIN F) manual reprint, Starter Relay specifications: "Starter Motor Relay B+ and Enable terminal Nuts .... 7-9 N.m (62-80 Lb/In)." — [workshop-manuals.com (search snippet)](https://workshop-manuals.com/ford/econoline_e350_1_ton/v8-7.3l_dsl_turbo_vin_f/starting_and_charging/starting_system/starter_relay/component_information/specifications/). A 1999 F-450 SD V10 page in the same series has the same structure. — [workshop-manuals.com F-450 SD 1999](https://workshop-manuals.com/ford/f_450_2wd_super_duty/v10-6.8l_vin_s/starting_and_charging/starting_system/starter_relay/component_information/specifications/)
- A community 7.3L torque chart lists the starter battery cable nut at 62–80 lb-in (7–9 N·m) and the solenoid B-terminal nuts at 80–124 lb-in. — [ford-trucks.com: updated torque chart](https://www.ford-trucks.com/forums/1744968-updated-torque-chart.html) (search snippet; not a Ford document)
- OpenLaborProject (2000–2003 Excursion 7.3L) lists the positive battery cable at 11 N·m (8 lb-ft) with "Do not overtighten" and the battery terminal at 8 N·m (6 lb-ft). The site says "some critical specs are estimated." — [OpenLaborProject battery-cable-positive](https://www.openlaborproject.com/torque-specs/ford/excursion/2000-2003/7.3l-v8-powerstroke/battery-cable-positive); [OpenLaborProject battery-terminal](https://www.openlaborproject.com/torque-specs/ford/excursion/2000-2003/7.3l-v8-powerstroke/battery-terminal)
- Do not use these for the Powerstroke: Ford Performance instruction sheet M-11000-SD73 (the 2020+ 7.3L gas "Godzilla" starter) gives the solenoid battery-cable nut at 106 lb-in (12 N·m), the solenoid control-wire nut at 53 lb-in (6 N·m), and starter bolts and ground-cable nut at 18 lb-ft (25 N·m). — [Ford Performance IS M-11000-SD73](https://performanceparts.ford.com/download/instructionsheets/IS_M-11000-SD73_012621.PDF)

### Inferences
- The 62–80 lb-in starter-relay figure appears in both a Ford-derived manual reprint for the same engine family and a community chart. That makes it the most credible value found, but it is for the Econoline application, not confirmed for the Super Duty.

### Gaps
- No primary 1999–2003 Super Duty Workshop Manual value for: battery clamp nut, starter motor B+ stud nut, alternator B+ output stud nut, or engine/body ground bolts.
- No 6.0L values were found.
- Each of these needs Section 414-01 (Battery, Mounting and Cables), 303-06 (Starting System) and 414-02 (Generator and Regulator) of the Ford Workshop Manual. I could not reach them in this session.
