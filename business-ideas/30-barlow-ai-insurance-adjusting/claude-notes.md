# AI Insurance Adjusting with Barlow — Claude's notes (not Sayuri's ideas)

From a December 14, 2026 conversation about competition. Unverified search results; check before relying on them. Sayuri's own words are in [verbatim-prompts.md](verbatim-prompts.md).

## Direction Sayuri leaned toward
- Workflow automation for independent adjusters, not photo damage analysis.

## Who's already there (Dec 14 search)
- Selling to independent adjusting firms: Agentech (used by AmerAdjust and Mid-America Catastrophe Services), claimOS, Wamy, Hesper, Avallon; Qumis for policy review.
- Photo and aerial damage analysis: Tractable, Nearmap, Swiss Re, Munich Re with Google, Verisk Xactimate.
- Tools for solo independent adjusters looked thin.

## Drone 3D scan idea (Dec 22 search)
- Outside is already done: SkyeBrowse builds a 3D model from one drone flight, measures the roof (area, pitch, edge lengths) and flags hail and wind damage for the inspector to approve (https://dronexl.co/2026/11/05/skyebrowse-roof-damage-analysis-one-drone-flight/). EagleView also makes 3D roof sketches and measurements for insurers (https://www.eagleview.com/product/eagleview-assess-insurance).
- Inside is harder: drones fly poorly in tight rooms without GPS, so interiors are usually scanned with a phone or a tripod camera. Which interior tools adjusters use wasn't checked.
- Where bob fits: bob (https://github.com/Bndrwe/bob, MIT), made by Sayuri's friend, lets AI agents build and render 3D models from short .pipe scripts. It reports volume, area and size, exports GLB, STL and OBJ, and has an MCP server. It only imports OBJ and STL (no raw scans, point clouds or GLB), so a scan would need converting first, and it can't spot damage by itself. It fits as a measuring and rendering helper, not the part that judges damage.
- Sharper pitch for Barlow: scan inside and out, and have one AI report that ties roof damage to interior damage. That combined part wasn't found already done.
