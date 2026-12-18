---
title: "Development of a Modular Multi-Cell Test Assembly and PC-Based Data Acquisition System for Electrochemical Exergy Storage Studies"
excerpt: "<b>First Prize</b>, NCIEP-2026, 40th Annual National Convention of IAPT, Amity University, Noida (October 2026).<br/>A 3D-printed 24-cell test assembly with real-time Arduino data acquisition and Python exergy analysis.<br/><img src='/images/media/nciep2026-setup.jpg' alt='Experimental setup' style='max-width:420px;margin-top:8px;'>"
collection: portfolio
---

**First Prize**, National Competition for Innovative Experiments in Physics (NCIEP-2026), 40th Annual National Convention of the Indian Association of Physics Teachers (IAPT), Amity University, Noida, 4–6 October 2026.
Funded by I2EDC, Innovation Centre, IIT Jammu.

## What I built

A modular test assembly for studying electrochemical exergy storage. Two 3D-printed housings hold **24 cells**, each a different electrode combination (aluminium, copper, nickel, magnesium, zinc, brass and graphite, in different shapes and sizes) in the same electrolyte (NaCl and vinegar). Two **Arduino Mega 2560** boards read every cell on its own analog channel, and a **Python** program records and analyses the data, so the system works as a simple battery management system.

* **Modular multi-cell assembly:** each housing tests 12 electrode combinations at once.
* **Synchronised loading:** a single jumper switches all loads (22 Ω, 100 Ω, 330 Ω) at the same instant, so cells can be compared fairly.
* **Exergy analysis:** measures how much available work each cell delivers and how much is lost.
* **Ragone plots:** energy versus power for every cell and for each whole battery.

## What it showed

* Cell voltage is set by the electrode **material**, not its geometry.
* Most of the voltage lost under load recovers within minutes, so the losses are kinetic rather than permanent consumption of the electrodes.
* A lower-voltage cell can deliver more exergy if its **internal resistance** is lower.
* Maximum power is delivered when the load resistance equals the internal resistance.

## Photos

<figure>
<img src="/images/media/nciep2026-cad.jpg" alt="3D CAD model of the cell housing" style="max-width:48%;display:inline-block;">
<img src="/images/media/nciep2026-housings.jpg" alt="3D-printed cell housings" style="max-width:48%;display:inline-block;">
<figcaption>CAD model (Onshape) and the two 3D-printed 12-cell housings.</figcaption>
</figure>

<figure>
<img src="/images/media/nciep2026-electrodes.jpg" alt="Electrode materials" style="max-width:48%;display:inline-block;">
<img src="/images/media/nciep2026-circuit.jpg" alt="Breadboards and Arduino boards" style="max-width:48%;display:inline-block;">
<figcaption>Electrode materials, and the load resistors with the two Arduino Mega boards.</figcaption>
</figure>

<figure>
<img src="/images/media/nciep2026-setup.jpg" alt="Full experimental setup">
<figcaption>The full experimental setup.</figcaption>
</figure>

<figure>
<img src="/images/media/nciep2026-electrodes-before-after.jpg" alt="Electrodes before and after discharge">
<figcaption>Electrodes before and after discharge and recovery.</figcaption>
</figure>

[Download the poster (PDF)](/files/nciep2026-poster.pdf)
