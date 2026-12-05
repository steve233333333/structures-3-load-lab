# Structures 3 Load Lab

An interactive, single-file visualisation of how aircraft structures respond to load. It covers thin-walled beam theory and plate bending and buckling, one view per topic. Change the load or the geometry and the shear flow, twist, warping, deflection or buckle pattern updates as you drag.

Everything is in one HTML file with no build step and no dependencies.

## Run it

Download `Structures 3 Load Lab.html` and open it in any modern browser. That is all.

The page loads its typefaces from Google Fonts. Offline it falls back to system fonts and still works.

## What is in it

### Thin-walled beams

| # | Topic | What responds |
|---|---|---|
| 1 | Open tube in torsion | Shear stress reversing through the wall thickness, twist and warping of the bar |
| 2 | Closed single-cell tube in torsion | Circulating Bredt-Batho shear flow; slit the tube to compare open against closed |
| 3 | Open and closed tubes in shear | Shear flow diagram, shear centre, and the twist when the load misses it |
| 4 | Structural idealisation | Real shear flow against the boom-and-panel staircase, from 4 to 36 booms |
| 5 | Multi-cell tubes in torsion and shear | Cell shear flows, web differences and the share of torque per cell |
| 6 | Translation of the cross-section | Bending, shear-strain and twist parts of the deflection |
| 7 | Warping of a closed tube | Corner warping, and the Neuber tube where it vanishes |
| 8 | Tapered beams | Boom force components taking shear off the web as the cut moves |
| 9 | Frame in a fuselage | Skin shear flow, ring bending moment and deformed shape |

### Plates

| # | Topic | What responds |
|---|---|---|
| 10 | Plate bending and twisting moments | Curvatures from Mx, My and Mxy, including the anticlastic saddle |
| 11 | Plates under transverse load | Navier series and Rayleigh-Ritz deflection and moment fields |
| 12 | Buckling fundamentals | A strut bowing past the Euler load, and load against end shortening |
| 13 | Buckling of rectangular plates | Buckle pattern re-forming with aspect ratio, the k curves, shear buckling |

## Using it

- **Sliders and buttons** set the load and geometry. Results are listed under *Response*.
- **Drag the load arrow** sideways in the shear topics to move its line of action. Find the shear centre by dragging until the twist disappears.
- **Drag a 3D view** to rotate it. Double-click to reset.
- **Hover** a wall or a chart for local values.
- Each topic has its own address (for example `#shear` or `#plate-buckling`), so a view can be bookmarked.
- Light and dark themes follow the system setting.

Colour is used the same way throughout: violet is the applied load and anything you control, graphite is structure, blue is shear flow, and the blue-to-red scale is always negative to positive.

## How it works

The thin-walled topics share one small solver. A cross-section is described as nodes, walls with a thickness, optional booms, and a list of closed cells. For a given shear force and torque it writes

- flow continuity at every node, including the jump at a boom,
- the same rate of twist for every cell,
- torque equivalence, with the St Venant term for open walls,

and solves the linear system for the shear flow in every wall and the rate of twist. The shear centre, warping displacements and the shear term of the unit-load method all come from the same solution. Curved walls are modelled as short flat panels.

The plate topics use closed-form results: Kirchhoff moment-curvature relations, Navier's double sine series, a one-term Rayleigh-Ritz shape for clamped edges, and the standard buckling coefficients.

Drawing is plain Canvas 2D.

## Checks

The solver was checked against textbook results and worked examples before the page was built on it:

| Case | Expected | Computed |
|---|---|---|
| Channel shear centre, e = 3b²/(h + 6b) | 9.375 mm | 9.375 mm |
| Two-cell wing section in torsion, q₁ and q₂ per unit torque | 2.809 × 10⁻⁷, 3.464 × 10⁻⁷ | 2.807 × 10⁻⁷, 3.471 × 10⁻⁷ |
| Rectangular tube corner warping, T(b/t_b − a/t_a)/8abG | exact | matches |
| Simply supported square plate, w = 0.00406 p a⁴/D | 0.00406 | 0.00406 |
| Ring frame moments, −¼, +0.285, −¾ × PR/π | exact | matches |

The small difference in the two-cell case comes from drawing the curved nose as 16 flat panels.

## Limits

- Linear, small-deflection theory. Deformations are magnified for drawing; the factor is printed on each view.
- Material is aluminium throughout: E = 70 GPa, G = 27 GPa, ν = 0.3.
- Torsion is St Venant torsion: ends are free to warp, and axial constraint stresses are not modelled.
- The post-buckled amplitude, the shear-buckling pattern and the "plate" line on the strut chart are indicative sketches, not solutions. They are labelled on the page.
- The clamped-edge buckling curve is a one-term Rayleigh-Ritz estimate (k = 7.29 against the exact 6.97), and the clamped plate under transverse load uses a one-term trial shape.

This is a study aid, not a design tool.

## Background

The topics and notation follow a third-year aircraft structures course (thin-walled beams, then plate bending and buckling), along the lines of Megson's *Aircraft Structures for Engineering Students*. The course notes themselves are not part of this repository.
