


Satisfactory No-Belt Base – Full 4-Level Grid

Legend:

[ ] = Storage / Chest
S   = Smelter
C   = Constructor
R   = Refinery
P   = Pipe / Fluid Flow
L   = Vertical Lift / Inserter
F   = Fluid Tank
PK  = Packaging / Bottling / Canister Machine

<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 25.2.5.2 (Windows)"/>
	<style type="text/css">
		@page { size: 8.5in 11in; margin: 0.79in }
		th p { font-weight: bold; orphans: 0; text-align: center; widows: 0; background: transparent }
		td p { orphans: 0; widows: 0; background: transparent }
		pre { background: transparent }
		pre.western { font-family: "Liberation Mono", monospace; font-size: 10pt }
		pre.cjk { font-size: 10pt; font-family: "NSimSun", monospace }
		pre.ctl { font-family: "Liberation Mono", monospace; font-size: 10pt }
		h1 { margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h1.western { font-family: "Liberation Serif", serif; font-weight: bold; font-size: 24pt }
		h1.cjk { font-size: 24pt; font-family: "NSimSun"; font-weight: bold }
		h1.ctl { font-family: "Lucida Sans"; font-size: 24pt; font-weight: bold }
		p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
		code.western { font-family: "Liberation Mono", monospace }
		code.cjk { font-family: "NSimSun", monospace }
		code.ctl { font-family: "Liberation Mono", monospace }
		strong { font-weight: bold }
	</style>
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr"><h1 class="western">
<strong>🟢 Level 1 – Basic Ingots &amp; Plates</strong></h1>
<pre class="western"><code class="western">Grid 8x8</code>

<code class="western">  </code><code class="western">1 2 3 4 5 6 7 8</code>
<code class="western">1 L L L L L L L L   ← Vertical lifts to Level 2</code>
<code class="western">2 S S S S S S S S   ← Smelters (Iron, Copper, Limestone, Coal, Caterium)</code>
<code class="western">3 C C C C C C C C   ← Constructors (Plates, Rods, Sheets, Quickwire)</code>
<code class="western">4 [Iron] [Copper] [Concrete] [Coal] [Caterium] [ ] [ ] [ ]   ← Storage</code></pre><p>
<strong>Notes:</strong></p>
<ul>
	<li><p>Row 1 lifts all smelted outputs to Level 2.</p></li>
</ul>
<hr/>

<h1 class="western"><strong>🟡 Level 2 – Intermediate Components
&amp; Chemicals</strong></h1>
<pre class="western"><code class="western">Grid 10x10</code>

<code class="western">  </code><code class="western">1 2 3 4 5 6 7 8 9 10</code>
<code class="western">1 L L L L L L L L L L   ← Input from Level 1</code>
<code class="western">2 S S S S S S S S S S   ← Smelters &amp; Refineries (Steel, Aluminum, Ficsite, Petroleum)</code>
<code class="western">3 C C C C C C C C C C   ← Constructors (Plates, Casings, Trigons, Polymers)</code>
<code class="western">4 R R R R R R R R R R   ← Chemical / Fuel Processing</code>
<code class="western">5 F F F F F F F F F F   ← Fluid Tanks</code>
<code class="western">6 C C C C C C C C C C   ← Modular Frames, Rotors, Stators, Motors, Heat Sinks</code>
<code class="western">7 [Steel] [Aluminum] [Ficsite] [Plastic] [Fuel] [Parts] [ ] [ ] [ ] [ ]  ← Storage</code>
<code class="western">8 L L L L L L L L L L   ← Lifts to Level 3</code></pre><p>
<strong>Notes:</strong></p>
<ul>
	<li><p>Row 1 receives inputs from Level 1 lifts.</p></li>
	<li><p>Row 8 lifts outputs to Level 3 machines.</p></li>
</ul>
<hr/>

<h1 class="western"><strong>🔴 Level 3 – Advanced Tech, Nuclear &amp;
Ammo</strong></h1>
<pre class="western"><code class="western">Grid 10x12</code>

<code class="western"> </code><code class="western">1 2 3 4 5 6 7 8 9 10 11 12</code>
<code class="western">1 L L L L L L L L L L L L   ← Input from Level 2</code>
<code class="western">2 C C C C C C C C C C C C   ← Electronics (Wire → Circuit Boards → AI Limiter)</code>
<code class="western">3 C C C C C C C C C C C C   ← Computers → Supercomputers → Neural Processors</code>
<code class="western">4 S S S S S S S S S S S S   ← Nuclear: Uranium / Plutonium → Fuel Rods</code>
<code class="western">5 R R R R R R R R R R R R   ← Ammo Production</code>
<code class="western">6 C C C C C C C C C C C C   ← Rocket Modules</code>
<code class="western">7 [Electronics] [Quantum/Alien] [Nuclear] [Ammo] [Rocket Modules] [ ] [ ] [ ] [ ] [ ] [ ] [ ]</code>
<code class="western">8 L L L L L L L L L L L L   ← Lifts to Level 4</code></pre><p>
<strong>Notes:</strong></p>
<ul>
	<li><p>Row 1 receives Level 2 outputs.</p></li>
	<li><p>Row 8 lifts items to packaging level.</p></li>
</ul>
<hr/>

<h1 class="western"><strong>🟣 Level 4 – Packaging Level</strong></h1>
<pre class="western"><code class="western">Grid 10x12</code>

<code class="western"> </code><code class="western">1 2 3 4 5 6 7 8 9 10 11 12</code>
<code class="western">1 L L L L L L L L L L L L   ← Input from Level 3</code>
<code class="western">2 PK PK PK PK PK PK PK PK PK PK PK PK   ← Package liquids</code>
<code class="western">3 PK PK PK PK PK PK PK PK PK PK PK PK   ← Package powders</code>
<code class="western">4 PK PK PK PK PK PK PK PK PK PK PK PK   ← Package solids</code>
<code class="western">5 PK PK PK PK PK PK PK PK PK PK PK PK   ← Package quantum/alien items</code>
<code class="western">6 [Packaged Fluids] [Packaged Powders] [Packaged Solids] [Packaged Alien/Quantum] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]   ← Storage</code></pre><p>
<strong>Notes:</strong></p>
<ul>
	<li><p>Row 1 lifts items directly from Level 3.</p></li>
	<li><p>Columns are dedicated per type to avoid congestion.</p></li>
</ul>
<hr/>

<h1 class="western"><strong>🌐 Base Overview</strong></h1>

Level | Purpose | Connectors
-- | -- | --
1 | Basic Ingots 				& Plates | Lifts (Row 				1) → Level 2
2 | Intermediate 				Components & Chemicals | Inputs: Row 				1 from L1; Outputs: Row 8 to L3
3 | Advanced 				Tech, Nuclear, Ammo | Inputs: Row 				1 from L2; Outputs: Row 8 to L4
4 | Packaging | Inputs: Row 				1 from L3; Outputs: Row 6 storage


<p><strong>Design Principles:</strong></p>
<ul>
	<li><p>Fully vertical flows; no belts.</p></li>
	<li><p>Each machine occupies one grid cell; storage adjacent.</p></li>
	<li><p>Zones per floor: Level 1 = Ingots, Level 2 = Intermediate,
	Level 3 = Advanced, Level 4 = Packaging.</p></li>
	<li><p>Expandable: add rows/columns, extra lifts per column.</p></li>
</ul>
</body>
</html>