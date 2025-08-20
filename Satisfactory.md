* [N]        = Resource Node
* [Node->S]  = Node feeds input chest [S]
* [S]        = Input Chest
* [M]        = Machine
* [P]        = Output Chest
* [OF]       = Overflow Chest
* [DU]       = Dimensional Depot
* [DU->TD]   = Dimensional Depot feeding Train Depot
* [TD]       = Train Depot
* [TD IN]    = Train Depot input slots
* [TD OUT]   = Train Depot output slots
* |          = vertical flow
* v          = downward flow
* ->         = horizontal flow
* ==>        = connector / DU link
* MKx        = Belt tier (MK1–MK6)
* [Input %->Output %] = Machine throughput

* ================ LEVEL 3 – END GAME NODES (TOP) =================
* * [N] Frame Node       [N] Ammo Node       [N] Fuel Rod Node
*       |                  |                  |
*       v                  v                  v
* [Node->S] Frame Chest [Node->S] Ammo Chest [Node->S] Fuel Rod Chest
*       |                  |                  |
*       ==> Connector       ==> Connector      ==> Connector
*       |                  |                  |
* [S] Frame/Motor     [S] Ammo/Consumable [S] Fuel Rod
*    |                   |                  |
*    v                   v                  v
* [M] Manufacturer MK4 [Input 100%->Output 85%]  [M] Assembler MK4 [Input 100%->Output 80%]  [M] Nuclear MK6 [Input 100%->Output 90%]
*    |                   |                  |
*    v                   v                  v
* [P] Frame/Motor       [P] Ammo Chest      [P] Fuel Rod
* [P] Reinf Plate       [P] Consumables     [OF] optional
*    |                   |                  |
*    v                   v                  v
* [OF] optional         [OF] optional      [OF] optional
*    |                   |                  |
*    v
* [DU->TD] feeds Train Depot
* MK6 Belts connect outputs to DU

* -----------------------------------------------------------------------------

* ================ LEVEL 2 – MID GAME NODES (MIDDLE) =================
* [N] Steel Node      [N] Plastic Node     [N] Circuit Node    [N] Fuel Node
*       |                  |                  |                  |
*       v                  v                  v                  v
* [Node->S] Steel Chest [Node->S] Plastic Chest [Node->S] Circuit Chest [Node->S] Packaged Fuel Chest
*       |                  |                  |                  |
*       ==> Connector       ==> Connector       ==> Connector      ==> Connector
*       |                  |                  |                  |
* [S] Steel Ingot    [S] Plastic/Rubber   [S] Circuit/Cable   [S] Packaged Fuel
*    |                 |                  |                    |
*    v                 v                  v                    v
* [M] Constructor MK2 [Input 90%->Output 80%] [M] Assembler MK2 [Input 85%->Output 75%] [M] Manufacturer MK2 [Input 80%->Output 70%] [M] Manufacturer MK3 [Input 100%->Output 90%]
*    |                 |                  |                    |
*    v                 v                  v                    v
* [P] Beams/Plates    [P] Components     [P] Motors/Frames    [P] Fuel Packs
* [OF] optional       [OF] optional      [OF] optional        [OF] optional
*    |                 |                  |                    |
*    v                 v                  v                    v
* [DU L2->L1]        [DU L2->L1]        [DU L2->L1]        [DU L2->L1]
* MK5 Belts connect outputs to DU

* -----------------------------------------------------------------------------

* ================ LEVEL 1 – STARTER NODES (BOTTOM) =================
* [N] Iron Node       [N] Copper Node      [N] Coal Node       [N] Uranium Node
*       |                  |                  |                   |
*       v                  v                  v                   v
* [Node->S] Iron Ore Chest [Node->S] Copper Ore Chest [Node->S] Coal Chest [Node->S] Uranium Ore Chest
*       |                  |                  |                   |
*       ==> Connector       ==> Connector       ==> Connector      ==> Connector
*       |                  |                  |                   |
* [S] Iron Ore      [S] Copper Ore     [S] Coal       [S] Uranium Ore
*    |                 |                  |               |
*    v                 v                  v               v
* [M] Smelter MK1 [Input 100%->Output 90%] [M] Smelter MK1 [Input 100%->Output 90%] [M] Generator MK1 [Input 100%->Output 95%] [M] Uranium Proc MK1 [Input 100%->Output 85%]
*    |                 |                  |               |
*    v                 v                  v               v
* [P] Iron Ingot      [P] Copper Ingot   [P] Fuel Chest   [P] Processed Uranium
* [OF] optional       [OF] optional      [OF] optional    [OF] optional
*    |                 |                  |               |
*    v                 v                  v               v
* [M] Constructor MK1 [Input 90%->Output 80%] [M] Constructor MK1 [Input 85%->Output 75%] [DU L1->TD]   [DU L1->TD]
* [Iron->Plate/Rod/Screw] [Copper->Wire/Cable]
* MK4 Belts connect outputs to DU

* -----------------------------------------------------------------------------

* ================ TRAIN DEPOT AT BOTTOM =================
* +------------------------------------------------------------+
* |                       [TD] Train Depot                   |
* | [TD IN] <- receives items via [DU->TD] from all levels   |
* | MK6 Belts deliver items from top DUs                        |
* | [TD OUT] -> sends items to Train Carriages / Rail Network |
* +------------------------------------------------------------+
