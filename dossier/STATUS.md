# Asset status — ear_right

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `ear_right` |
| system | sensory, vestibular |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/ear_right.vibe` (26995 bytes) |
| working_dir | `working/ear_right/` |
| working_10d_bytes | 778816 |
| stills_present | true |
| teaching_cut | working/ear_right/r9e-retry/  
  stamp `20261202-180732-541446-8532-7fddf3f9`  
  HMC SHA-256 `1e8d5700f76de39a5780931b458ce87e099502ceeb1f9dd526596c1fa7639578` |
| named_parts | pinna, external canal, tympanic membrane, middle-ear cavity, cochlea schematic, semicircular canals |
| recipe | pinna loft remesh 0.30 CC1; fat meatus path-extrude from lateral pinna face through wrap; TM disc; middle-ear outer minus solid cavity remesh 0.20 CC1; cochlea spiral; 3 SCC torus lofts; coronal bisect wrap+TM only (pinna and canal uncut). compile_emf [6,6,6]. No hollow-shell union. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named pinna, canal, drum, middle-ear air space, cochlear coil and three semicircular rings so a welfare conversation can point at hearing-aid seating, otitis media, eardrum perforation, sensorineural loss, or vestibular failure.

## Evidence

Independent supervisor R9E, native stills only (producer alleged is not the ledger). Live front (`r9e-retry/front-view-assumed.png`): peach pinna on patient-right, red canal continuous into ivory wrap, amber coil, three SCC rings. Live 3Q (`r9e-retry/three-quarter-view-assumed.png`): canal seated pinna-to-wrap; no grey gap; no free circular end-cap. Live side: pinna blob with gimbal through it. Cutaway front and 3Q: wrap opened; pale-gold TM disc nameable in the remaining ivory; canal continuous; cavity mouth is the opened wrap. Schematic (pelvis-class). Six named territories pointable. Not pathology-grade. Not promoted. Visual gate **FAIL**. overlay_ok false (no condition overlay).

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Helix/antihelix/concha/lobule and a lateral meatus opening; canal lumen through TM into the cavity; keep the six named territories.

## History

- 2026-12-02 — Independent supervisor R9E **teaching_cut**. Native stills: 3Q meatus continuous (no grey gap, no free end-cap); cutaway opens wrap with pale-gold TM disc nameable. Visual gate **FAIL**. overlay_ok false. Not promoted.
- 2026-12-02 — R9e retry produce. EXIT=0. stamp `20261202-180732-541446-8532-7fddf3f9`. HMC SHA-256 `1e8d5700f76de39a5780931b458ce87e099502ceeb1f9dd526596c1fa7639578`. Working `.10d` 778816 bytes. Cutaway stills copied to `working/ear_right/r9e-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9d **named_block_in**. Front looks docked; 3Q (`r9d-retry`, `preview`, `preview-cutaway`) still has a grey gap and a free canal end-cap. Cutaway stills do not show TM or opened cavity. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — R9d retry produce. EXIT=0. stamp `20261202-153335-020738-28148-5997e450`. Working `.10d` 717376 bytes. Cutaway stills copied to `working/ear_right/r9d-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9c **named_block_in**. Front looks docked; 3Q still has a grey gap and a free canal end-cap. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — R9 retry produce. EXIT=0. stamp `20261202-151949-900920-48796-fe5d304f`. HMC SHA-256 `27120c84686b3ab19282c8a2dd5446b0cef50e5bee130a02f42d9e0686fdcfe9`. Working `.10d` 716352 bytes. Cutaway stills copied to `working/ear_right/r9-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — R9 retry produce. EXIT=0. stamp `20261202-151353-392341-36256-6f192958`. HMC SHA-256 `15fac2377ceef0dea51fff1037177fcf5d55248ea4dbe11221d57510ed064ffc`. Working `.10d` 716352 bytes. Cutaway stills copied to `working/ear_right/r9-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — R9 retry produce. EXIT=0. stamp `20261202-151155-079594-38820-385b64c3`. HMC SHA-256 `0a0998f853fa55c3cf192a3798651789e383e85021ca33a86e059f2f1e0b791b`. Working `.10d` 716352 bytes. Cutaway stills copied to `working/ear_right/r9-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor **downgraded** to **named_block_in**. Six named overlays are pointable; coronal cut severs pinna from canal (floating toy). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R3-EARS teaching CAD v1 produced. Native stills opened. Producer alleged teaching_cut. Visual gate **FAIL**. EXIT=0.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 4064 bytes. Working `.10d` 10368 bytes.
