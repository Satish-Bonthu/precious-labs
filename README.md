# Precious Labs

**[Open the labs](https://labs.preciouscompute.com/) · [Guided experiments](#guided-experiments) · [Report an issue](https://github.com/Satish-Bonthu/precious-labs/issues/new)**

What changes when you move a loudspeaker, lengthen a room or reshape an instrument? Choose an experiment below, make a prediction and change one parameter at a time. Each preview opens a working lab in your browser.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/room-resonance/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/room-resonance.gif" width="100%" alt="Room Resonance preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/room-resonance/">Room Resonance →</a></strong><br>
Find pressure nodes in a rectangular room.
</td>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/room-excitation/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/room-excitation.gif" width="100%" alt="Room Excitation preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/room-excitation/">Room Excitation →</a></strong><br>
Move a source in a simulated sound field.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/didgeridoo/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/didgeridoo.gif" width="100%" alt="Didgeridoo preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/didgeridoo/">Didgeridoo →</a></strong><br>
Follow a pressure pulse through a curved bore.
</td>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/tsunami/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/tsunami.gif" width="100%" alt="Iceland Tsunami preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/tsunami/">Iceland Tsunami →</a></strong><br>
Trace a wave across the Reykjavík coastline.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/viking-hrtf/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/viking-hrtf.gif" width="100%" alt="Viking HRTF preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/viking-hrtf/">Viking HRTF →</a></strong><br>
Compare measured responses around a mannequin.
</td>
<td width="50%" valign="top">
<a href="https://labs.preciouscompute.com/"><img src="https://raw.githubusercontent.com/Satish-Bonthu/Satish-Bonthu/c2a847fb9ccc7e4874147d884dba8d0f6fbe3648/assets/labs/explore.jpg" width="100%" alt="Explore all labs preview"></a><br>
<strong><a href="https://labs.preciouscompute.com/">Explore all labs →</a></strong><br>
Choose another experiment in the directory.
</td>
</tr>
</table>

## Guided experiments

### 1. Check a room resonance by hand

In [Room Resonance](https://labs.preciouscompute.com/room-resonance/), use a rectangular room with rigid walls and a sound speed of 343 m/s. Follow the same axial mode (1, 0, 0) as you change the length. Its frequency is $f = c/(2L)$.

| Length | Analytical frequency | Pressure node |
| --- | --- | --- |
| 5 m | 34.30 Hz | 2.5 m |
| 10 m | 17.15 Hz | 5 m |

These are analytical predictions. Compare them with the lab display. Track the mode indices because the order of the frequencies can change.

### 2. Separate source position from room geometry

In [Room Excitation](https://labs.preciouscompute.com/room-excitation/), keep the microphone, source signal and room fixed. Choose a longitudinal mode within the source bandwidth. Move the source from near an end wall to a pressure node of that mode. Why can the peak change in strength while its natural frequency stays the same?

### 3. Change the bore

In [Didgeridoo](https://labs.preciouscompute.com/didgeridoo/), record the first two resonance peaks. Increase the bell diameter while keeping the length and inlet fixed. Compare the two frequency shifts.

### 4. Follow a coastal wave

In [Iceland Tsunami](https://labs.preciouscompute.com/tsunami/), compare the first arrival and peak water level at two virtual gauges. Does the wave arrive first at the site with the largest peak? This exploratory simulation is for learning and research only. Use official guidance for emergency planning.

### 5. Compare left and right ears

In [Viking HRTF](https://labs.preciouscompute.com/viking-hrtf/), choose a source to one side of the mannequin. Compare the measured head-related transfer functions at both ears, then choose a source on the opposite side. Which frequency bands show the largest differences?

## Research and feedback

For background on my work in room acoustics, see [Stable Model Reduction for Time-Domain Room Acoustics](https://doi.org/10.1002/nme.70295) and the [ACUTE research project](https://acute.hi.is/projects/reduced-order-modeling-rom-of-room-acoustic-simulations/).

This repository hosts public guides and previews. The application source and solver implementations remain private.

[Suggest an experiment or report a problem](https://github.com/Satish-Bonthu/precious-labs/issues/new). Include the lab, browser, settings, expected result and what you observed. Issues are public, so omit confidential data.

**15 December 2026** · First public guide covering five experiments. [Satish Bonthu](https://github.com/Satish-Bonthu)
