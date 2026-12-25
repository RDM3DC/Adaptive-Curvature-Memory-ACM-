# Curve Memory compressed computation research — CM-C01 to CM-C10

Offline research snapshots, 2026-12-25. These archives preserve the original implementations, tests, negative controls, limitations, examples and benchmark evidence. They do not change the production codec or CAD kernel. Verify SHA-256 before unpacking into isolated scratch directories. Follow the individual archive README files.

| ID | Experiment | Archive |
|---|---|---|
| CM-C01 | Exact Boolean volume queries on recursive intervals | [cm_compute_lab.zip](archives/cm_compute_lab.zip) |
| CM-C02 | Curved Boolean area and shared hierarchies | [cm_curved_lab.zip](archives/cm_curved_lab.zip) |
| CM-C03 | Direct computation on curvature/length glyphs | [cm_glyph_lab.zip](archives/cm_glyph_lab.zip) |
| CM-C04 | Retained curved Boolean boundary ranges | [cm_boolean_lab.zip](archives/cm_boolean_lab.zip) |
| CM-C05 | Recursive Boolean state and persistent history | [cm_recursive_lab.zip](archives/cm_recursive_lab.zip) |
| CM-C06 | Previously unseen moving cutters | [cm_moving_cutter_lab.zip](archives/cm_moving_cutter_lab.zip) |
| CM-C07 | Connected-region interior boundary edits | [cm_connected_lab.zip](archives/cm_connected_lab.zip) |
| CM-C08 | Continuous curved boundary edits | [cm_continuous_boundary_lab.zip](archives/cm_continuous_boundary_lab.zip) |
| CM-C09 | 3D height-field subtraction | [cm_surface3d_lab.zip](archives/cm_surface3d_lab.zip) |
| CM-C10 | Rotated 3D implicit cutters | [cm_rotated3d_lab.zip](archives/cm_rotated3d_lab.zip) |

## Evidence boundary

These experiments demonstrate restricted mathematical computation without full geometry reconstruction and local/persistent edits. Conventional indexed, analytic and persistent controls often match or outperform the prototypes. The early recursive tests exploit repeated structures; later tests remove some of those restrictions. The 3D examples are implicit height-field solids with cylindrical or ellipsoidal subtraction, not a general editable B-rep kernel. Numerical integrations have tolerances. No unique millionfold end-to-end advantage, universal scaling theorem, or production readiness is established. The original failed tests and rejected operations are retained where present in the archives.
