Ultimate Chest Factory – All Items Storage (Top Floor)
Legend

[CF] = Chest Factory (top-floor storage hub)

↑ = Vertical lift from lower floors

[C] = Constructor
[A] = Assembler
[R] = Refinery
[S] = Splitter
[CH] = Chest
[TD] = Train Depot

|| = Floor module boundary

|| Module: Chest Factory – Complete Storage Hub ||

* [CF] ← Iron Ore ↑
* [CF] ← Copper Ore ↑
* [CF] ← Limestone ↑
* [CF] ← Crude Oil ↑
* [CF] ← Water ↑
* [CF] ← Iron Ingot ↑
* [CF] ← Copper Ingot ↑
* [CF] ← Steel Ingot ↑
* [CF] ← Iron Plate ↑
* [CF] ← Iron Rod ↑
* [CF] ← Screws ↑
* [CF] ← Copper Wire ↑
* [CF] ← Cable ↑
* [CF] ← Concrete ↑
* [CF] ← Steel Beam ↑
* [CF] ← Encased Industrial Beam ↑
* [CF] ← Modular Frame ↑
* [CF] ← Heavy Modular Frame ↑
* [CF] ← Rotor ↑
* [CF] ← Motor ↑
* [CF] ← Steel Pipe ↑
* [CF] ← Plastic ↑
* [CF] ← Rubber ↑
* [CF] ← Circuit Board ↑
* [CF] ← Smart Plating ↑
* [CF] ← Fuel ↑
* [CF] ← Packaged Fuel ↑
* [CF] ← Battery ↑

* || Module: Final Product Assemblers ||

* Iron Plates   ↓ [A] Modular Frame ↑ → ↑ Chest Factory
* Modular Frame + Steel Plate + Screws ↓ [A] Heavy Modular Frame ↑
* Steel Beam + Concrete ↓ [A] Encased Industrial Beam ↑
* Rotor ↓ [A] Motor ↑
* Smart Plating ↓ [A] Smart Plating ↑
* Crude Oil ↓ [R] Fuel → [C] Packaged Fuel ↑
* Sulfuric Acid + Copper ↓ [A] Battery ↑

* ↑ All outputs feed vertical lifts to top-floor Chest Factory

* || Module: Electronics & Circuits ||

* Copper Wire + Plastic ↓ [A] Circuit Board ↑ → ↑ 5th-floor assemblers
* Copper + Steel + Circuit Board ↓ [A] Smart Plating ↑

* || Module: Intermediate Machines ||

* Iron Plates + Screws ↓ [A] Reinforced Iron Plate ↑ → ↑ 4th-floor electronics
* Modular Frame + Steel Plate + Screws ↓ [A] Heavy Modular Frame ↑ → ↑ 5th-floor
* Rotor + Modular Frame ↓ [A] Motor ↑ → ↑ 5th-floor
* Steel Ingot ↓ [C] Steel Pipe ↑
* Oil ↓ [R] Plastic → [C] Plastic ↑
* Oil + Water ↓ [R] Rubber → [C] Rubber ↑

* || Module: Basic Components ||

* Iron Ingot ↓ [C] Iron Plate ↑ → ↑ 3rd-floor intermediate
* Iron Ingot ↓ [C] Iron Rod → [C] Screws ↑
* Copper Ingot ↓ [C] Wire → [C] Cable ↑
* Limestone ↓ [C] Concrete ↑
* Steel Beam ↓ [A] Encased Industrial Beam ↑

* || Module: Train Depot & Raw Materials ||

* [TD] Train Depot
*  ┌─────────┬─────────┬─────────┬─────────┐
*  │ Iron Ore│ Copper Ore│ Limestone│ Crude Oil│
*  ↓         ↓           ↓          ↓
*  [C]       [C]         [C]        [R] Fuel
*  ↓         ↓           ↓          ↓
*  || Vertical lifts feed 2nd-floor basic components

* [S] → [CH] (overflow chest for excess materials)
* [S] → loop back to inputs or storage
* + junctions merge multiple lines efficiently


