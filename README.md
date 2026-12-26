# LG RT-21CB55M RGB mod (MC-049B chassis)

Analog RGB input for the LG RT-21CB55M, a 21" curved-tube CRT TV on the MC-049B chassis. Three RCA sockets feed RGB straight into the jungle chip, sync comes from the existing composite input, and a panel switch drives the fast-blank line. Tested with a MiSTer FPGA.

The result is a very sharp, clean RGB picture on a set that only ever shipped with phono AV inputs.

> **Safety.** A CRT holds lethal voltages, including after it is unplugged: the anode, the mains filter capacitor and the neck board. Discharge the tube, keep one hand away from the chassis while measuring, and do not attempt this without CRT experience. Everything here is at your own risk.

---

## The set

| Item | Value |
|---|---|
| Model | LG RT-21CB55M (export multi-system build, February 2005) |
| Chassis | MC-049B |
| Jungle / micro | IC11, Micronas VCT49xx (VCT4973F on this board) |
| Inputs as shipped | Phono AV only. The SCART footprint (JK202) is populated with a 6-pin phono block |
| Service manual | The MC-049B manuals for RT-21FB55 / FA35 / CT-20T25M etc. all share one parts list and schematic |

**This board does not match the manual.** Several positions differ from the schematic and layout drawing: the 22 µF RGB coupling caps (C224 to C226) do not exist, R526 is a wire link instead of a resistor, the colour order at the IC caps differs, and several electrolytic values differ (470 µF where the manual lists 1000 µF). Treat the manual as a guide to the circuit, and verify every position on your own board before soldering.

---

## How it works

The VCT49xx has analog RGB inputs and a fast-blank (FBIN) input, both used for SCART on other models. On this build they are left unconnected:

- The RGB inputs have empty positions for their 0.1 µF coupling caps.
- The fast-blank input (pin 78) is **held at ground by a factory wire link in the R526 position**. That link is the reason a SCART-style mod appears to do nothing on this board.

The mod fits the coupling caps, feeds them directly from RCA sockets, replaces the R526 link with the intended pull-down resistor, and adds a switched blanking voltage.

```
RGB, per channel

  RCA centre ──┬──────────── wire ──────────── C515/C516/C518 ──── IC11 RGB input
               │                               (0.1 µF, socket-side pad)
              75 Ω
               │
  RCA shell ───┴── signal ground


Fast blank

  +5 V (J537) ── 750 to 820 Ω ── switch lug B
                                  switch centre ── R505 (100 Ω) ──┬── IC11 pin 78 (FBIN)
  ground ──────────────────────── switch lug A                    │
                                                                1.2 kΩ (R526)
                                                                  │
                                                                ground
```

Sync comes from the composite signal on the existing V-IN phono jack. With the switch at **RGB on**, the chip overlays the RGB inputs on the composite input's timing.

---

## Build

### 1. RGB inputs

1. Fit **0.1 µF** ceramic capacitors in **C515, C516 and C518** (beside IC11, near the pin 75 to 80 corner).
2. **Remove the links J541, J542 and J543.** They connect the caps to the old SCART front end, which has its own 75 Ω terminations (R204, R205, R213). Left in, every channel is terminated twice (about 37 Ω) and the picture is half as bright.
3. Mount three RCA panel sockets (red, green, blue).
4. At each socket, solder a **75 Ω** resistor from the centre lug to the shell lug.
5. Run a wire (screened cable preferred) from each socket centre to the **socket-side pad** of its cap: the pad that does **not** ring through to the IC pin.
6. Bridge the three socket shells together and take one ground wire to a signal-ground pad near JK202 (one that rings to the video jack's outer ring).

**Which cap is which colour.** On the author's board the mapping did not follow the schematic. It was found by injection (see Testing): C515 gave red, C516 blue, C518 green. Test yours before wiring.

### 2. Fast blank

1. **Remove the wire link in R526** and fit a **1.2 kΩ** resistor in its place. Before this, IC11 pin 78 rings dead short to ground.
2. Fit **R505, 100 Ω**. Leave J544 and R219 empty: the switch wire goes straight to R505.
3. Identify R505's two pads with a continuity tester: the pad that rings to pin 78 is the IC side. The **other pad is the switch side**.
4. Wire an SPDT toggle:
   - **Centre lug** to R505's switch-side pad.
   - **One end lug** to signal ground.
   - **Other end lug** through the series resistor to **+5 V**.
5. The +5 V source used is the link marked **J537 (5V)** on the solder side, the middle of three vertical parts (L504 3.3 V, J537 5 V, J562 33 V). It rings to the 5 V rail. Keep joints away from J562, which carries 33 V.

**Series resistor value.** The first version used 1.5 kΩ, which puts pin 78 at about 2.1 V. That switched to RGB, but the chip only partly mixed it in: the RGB picture and the TV's own on-screen menu were noticeably dim. **750 to 820 Ω** (pin 78 at about 2.8 to 2.9 V) fixed the menu. Do not go below 750 Ω: at 680 Ω pin 78 reaches about 3 V, the top of the SCART range.

| Series resistor | Pin 78 (5 V rail) |
|---|---|
| 1.5 kΩ | about 2.1 V (partial mix, dim) |
| 1.2 kΩ | about 2.4 V |
| 1 kΩ | about 2.6 V |
| 820 Ω | about 2.8 V |
| 750 Ω | about 2.9 V |

### 3. Service menu

Service mode is entered with the **IN-START** key on an LG service remote (NEC address 0x04, command 0xFB, raw 0x20DFDF20). CH up/down selects, VOL up/down changes, TV/AV exits.

- **OPTION2 SCART1 is not required.** RGB works with it at 0.
- With **SCART1 = 1**, the micro reads the floating AV1-ID line as active and forces the set to AV1, taking over the TV channels. Leave it at **0**.

In RGB mode the user picture controls (brightness, contrast) are greyed out: the chip uses fixed RGB settings. If RGB looks too dim relative to the source, raise **WDR R, G, B** equally in the service menu, then turn the composite and TV contrast down in the user menu to compensate.

---

## Testing

Unplugged:

| Check | Expected |
|---|---|
| Each socket centre to its shell | about 75 Ω (about 37 Ω means double termination: remove J541 to J543) |
| Socket centre to socket centre | silent on the buzzer |
| Each socket centre to its cap's socket-side pad | beeps |
| IC11 pin 78 to ground | no dead short (about 1.2 kΩ) |
| Switch centre lug | rings to 5 V side in one position, ground in the other |

Powered, black probe on the tuner can, switch at RGB on: J537 about 5 V, pin 78 about 2.8 V.

**Injection test.** This proves the path into the chip, and the colour of each cap, without a working RGB source. With composite connected to V-IN as normal and the RGB cables unplugged, tack a temporary wire from the JK202 V-IN pad to a cap's socket-side pad and switch to RGB on. The composite picture appears, sharper than usual, tinted the colour of that channel. Do this on one channel **before** populating all three.

---

## Parts

Stock codes are Mantech (South Africa).

| Qty | Part | Where | Mantech code |
|---|---|---|---|
| 3 | 0.1 µF 50 V ceramic | C515, C516, C518 | 72M7689 |
| 3 | 75 Ω 1/4 W | Socket terminations | 14MB-260 |
| 1 | 1.2 kΩ 1/4 W | R526 (replaces factory link) | 72M3772 |
| 1 | 100 Ω 1/4 W | R505 | ME108539 |
| 1 | 750 to 820 Ω 1/4 W | Blanking series resistor | (2 × 1.5 kΩ in parallel = 750 Ω, 72M1090-A) |
| 1 each | RCA panel socket, red / green / blue | Rear panel | 14MB-410 / 14MB-424 / 14MB-414 |
| 1 | SPDT ON-ON toggle | Rear panel | 14M6450 |

The 0.1 µF parts used were Y5V ceramics. They work as coupling caps; X7R or film would be the better choice.

---

## First attempt: the SCART route

The first version tried to complete LG's own SCART front end, as used on the SCART models of this chassis, and feed it from RCA sockets wired to the R, G and B pads of the JK202 footprint. It got a long way before being abandoned.

**What was built**

| Stage | Parts fitted | Result |
|---|---|---|
| Input filter, per channel | 10 µH inductors L204, L206, L207; 75 Ω terminations R204, R205, R213; 470 pF filters C206, C204, C203 | Fitted and checked by continuity |
| Link array (three rows of three holes) | One long link per row, in place of J204 + R218, J203 + R217, J202 + J201 | Fitted. On this artwork the rows are in series in the RGB path, not the DVD route the schematic shows (confirmed by continuity from J204 to L204) |
| Links to the IC | J541, J542, J543 | Fitted |
| IC coupling caps | C515, C516, C518 (0.1 µF) | Fitted, and kept in the final design |
| Fast blank | J544 and R505, switch wire on the IC side of the R219 position | Did not work, see below |

**Board differences found along the way:** no C224 to C226 coupling caps and no J205, J220, J222 links (the IC caps do the coupling instead); R213 is a bare position, easily confused with the fitted C214 beside it; and the green channel's L206, R205 and C204 were missed at first because their outlines sit in a tight stack.

**How far it got**

1. **Continuity was good** from each socket, through the filter and link array, to the near pad of its IC cap.
2. **Fast blank via R219 failed.** Neither R219 hole rang through to R505 (one pad also lifted during desoldering), so the switch wire was moved directly onto R505. J544 was then left out.
3. **Pin 78 was found shorted to ground.** Tracing it led to the **R526 position, fitted with a wire link**. Replacing it with 1.2 kΩ made blanking work: the screen switched to the RGB inputs, but stayed black.
4. **Injection testing** showed the chip was fine. Composite video injected at a cap's socket-side pad gave a picture (sharper than composite, tinted that channel's colour). The same signal injected at the link array or at the JK202 pads gave nothing. So the signal was being lost between the link array and the IC caps, despite good continuity.
5. At that point the front end was bypassed: sockets wired straight to the IC caps, with 75 Ω at each socket. That worked immediately.

**Loose end.** The cause of the lost signal was never pinned down, and the evidence conflicts. Later, the sockets read about 37 Ω to ground, meaning the old front end's 75 Ω resistors were still connected to the IC caps through J541 to J543. So there was a DC path from cap to front end, yet a signal injected on the front end side never showed. Removing J541 to J543 isolated the old front end and restored full brightness. If you want to finish the SCART route properly, that stretch (link array to J541 to J543 to the caps) is where to look, ideally with a scope.

**Takeaways:** the SCART route is a perfectly valid way to do this mod **on a board that matches the MC-049B manual** (for example the RT-21FB55 series it was written for): the front end is LG's own design, and on a matching board you only need to populate it. It failed here because this RT-21CB55M's artwork differs from the manual in too many places. Compare your board against the layout drawing first: if it matches, the SCART route is the neater build; if it doesn't, wire direct as described above. Either way the R526 link must be replaced and R505 fitted. The parts from the first attempt are still on the author's board, now disconnected.

---

## Lessons from the build

- **Do not trust the manual for this board.** Verify each position by continuity, and prove the signal path with the injection test before soldering the full design. The first version of this mod rebuilt LG's whole SCART front end (inductors, 75 Ω resistors, 470 pF filters, link array) and the signal never reached the chip through it. Direct wiring to the IC caps is simpler and works.
- **The board is fragile.** It is a cheap single-sided paper laminate: a solder sucker's recoil, or more than a couple of seconds of heat, lifts pads and tracks. Use desoldering braid and flux, and check every reworked joint for a lifted pad.
- **The R526 link** is the key discovery. Without replacing it, nothing on the blanking line has any effect.
- **Blanking level matters.** At about 2.1 V the VCT49xx partly mixes RGB with black. About 2.8 V gives full RGB.

---

## Recap notes (same set)

A recap was done at the same time. Notes that differ from the manual:

- **C829 is a 3.3 µF 50 V bipolar** (non-polarised) capacitor in the power supply. Do not replace it with a polarised part.
- Many positions use different values from the manual's parts list (for example C415 and C419 are 470 µF 25 V, not 1000 µF). **Replace like for like from the part you remove**, not from the manual.
- After the recap the set showed a dark, slow-to-appear, soft picture. Refitting the original C831, C833 and C830 cured it, with no visible joint or polarity fault, which suggests a faulty new part or a marginal joint.
- The neck board caps C901 and C904 (4.7 µF 250 V) are on the 185 V video supply. C904 has neither lead on ground: positive to IC901 pin 6, negative to D904 and G1. Follow the board marking.

---

## Licence

This documentation is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt it, including commercially, as long as you give credit and link back to this repository. See [LICENSE](LICENSE) for the full text.

© 2026 jomardl
