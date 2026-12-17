---
permalink: /blogs/
title: "Blogs"
author_profile: false
---

<img class="blog-hero" src="/images/hero-energy.jpg?v=7" alt="Kartik Solanki: battery and energy-storage materials research">

## Seeing inside a battery electrode

A battery electrode looks like a flat black coating, but under an X-ray nano-CT scanner it turns out to be a crowded, three-dimensional structure. These six images come from one open-access study in *Nature Communications* that scanned a lithium-ion cathode and used the 3D data to build a model of how ions move through it. I chose them because they show, in one sequence, how a real electrode is built and why its internal geometry decides how well a battery performs.

<p class="blog-credit">All images below are cropped from Fig. 2 of X. Lu, A. Bertei, D. P. Finegan, C. Tan <em>et al.</em>, "3D microstructure design of lithium-ion battery electrodes assisted by X-ray nano-computed tomography and modelling", <em>Nature Communications</em> (2020), <a href="https://doi.org/10.1038/s41467-020-15811-x">doi:10.1038/s41467-020-15811-x</a>. Reused under the <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> licence; the panels were cropped from the original figure. The descriptions are my own reading of the figure caption.</p>

<div class="blog-entry" id="panel-a">
<span class="fc" style="--x:4;--y:1.5;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="X-ray CT volume of a battery cathode with a cut corner" loading="lazy"></span>
<div>
<h3>a. The electrode as a 3D volume</h3>
<p>The reconstructed volume of the cathode, shown in greyscale. White is the NMC active material (the particles that store lithium), dark grey is the carbon-binder domain, and black is empty pore space. A corner is cut away to show the inside. The scale bar is 10 µm.</p>
</div>
</div>

<div class="blog-entry" id="panel-b">
<span class="fc" style="--x:35;--y:1.5;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="Segmented three-phase electrode: pore, NMC and carbon binder" loading="lazy"></span>
<div>
<h3>b. Three phases, separated</h3>
<p>The same volume after segmentation, with each phase given its own colour: pore, NMC and carbon-binder domain. Once the phases are separated, quantities such as porosity and contact area can be measured directly instead of guessed.</p>
</div>
</div>

<div class="blog-entry" id="panel-c">
<span class="fc" style="--x:70;--y:1.5;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="Pore space coloured by pore size around NMC particles" loading="lazy"></span>
<div>
<h3>c. How wide are the pores?</h3>
<p>The pore phase is coloured by size, with NMC particles shown alongside. Ions travel through the electrolyte-filled pores, so narrow necks and small pores slow them down. The colour bar runs up to 1.5 µm.</p>
</div>
</div>

<div class="blog-entry" id="panel-d">
<span class="fc" style="--x:4;--y:28;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="Map of lithium-ion diffusive flux through the pore network" loading="lazy"></span>
<div>
<h3>d. Where the lithium ions flow</h3>
<p>A map of the Li<sup>+</sup> diffusive flux in the pore phase, used to estimate effective mass transport through the electrode. The bright regions are the routes that carry most of the flux; the dark grey particles around them are the obstacles the ions must go round.</p>
</div>
</div>

<div class="blog-entry" id="panel-e">
<span class="fc" style="--x:35;--y:28;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="Individual NMC particles identified and coloured separately" loading="lazy"></span>
<div>
<h3>e. Every particle identified</h3>
<p>Each individual NMC particle is identified and given its own colour. This turns a block of grey voxels into a list of separate particles, each with its own size and shape, which is what the later analysis is built on.</p>
</div>
</div>

<div class="blog-entry" id="panel-f">
<span class="fc" style="--x:70;--y:28;--w:27;--h:22.5"><img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-020-15811-x/MediaObjects/41467_2020_15811_Fig2_HTML.png" alt="Shape, orientation and size of each NMC particle visualised" loading="lazy"></span>
<div>
<h3>f. Shape, orientation and size</h3>
<p>The shape, orientation and size of every particle, drawn together. Particles that are not spherical and not randomly oriented change how ions reach their surfaces, which is why the study goes on to look at sphericity and orientation (panels h and i of the original figure).</p>
</div>
</div>

<hr>

## Where the voltage comes from

<div class="blog-entry blog-wide" id="energy-diagram">
<img src="{{ site.baseurl }}/images/blog/energy-diagram.jpg?v=2" alt="Electrochemical energy diagram of a battery">
<div>
<h3>The electrochemical energy diagram</h3>
<p>This is the energy-level picture made famous by Goodenough. It shows the electron energy level of each electrode (&mu;<sub>A</sub> for the anode, &mu;<sub>C</sub> for the cathode) and the electrolyte's stability window between its LUMO and HOMO levels. The gap between the two electrode levels is the cell voltage, <em>eV</em><sub>OC</sub>.</p>
<p>It explains in one picture why a battery has the voltage it has, and why that voltage cannot exceed the window without the electrolyte breaking down. The thin green strip at the anode is the SEI, the layer that forms on it from the electrolyte.</p>
<p class="blog-credit">Schematic drawn by me for this site; it is an illustration of the concept, not measured data.</p>
</div>
</div>

[Back to home](/)
