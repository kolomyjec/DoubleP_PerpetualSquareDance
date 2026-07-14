# DoubleP Perpetual Square Dance

A generative motion-graphics piece: four couples of primitive-shape "Pepe" characters dance an algorithmic, procedurally-choreographed square dance, forever, with no two run-throughs alike. Built in Three.js as a single self-contained HTML file, it launches and runs unattended — controlled randomness supplies the variety, while every movement is engineered to return the dancers to a perfect home formation, so the illusion of a real, disciplined square dance never breaks.

## Concept

Four couples stand at the corners of a 4x4 grid dance floor, viewed from a fixed "caller's view" camera — as if the viewer were on stage in front of the band. A library of ten classic square-dance movements (Forward and Back, Dosado, Allemande, Circle, Promenade, Pass Thru, Right and Left Grand, Right Left Swing, Half Sashay with Return, and Men's/Women's Star) plays out in an endless, shuffled sequence. A small on-screen dialog lists the current sequence and highlights the call in progress, scrolling along as it plays.

## How the choreography is generated

Each cycle, the piece shuffles the nine movements after the opener into a fresh, unique order (Forward and Back always leads, as a consistent "attention" opener). Movements with more than one traditional variation — Allemande Left vs. Right, Circle Left vs. Right, and the four Men's/Women's, Left/Right Star combinations — are chosen by coin flip each time they come up. When a sequence finishes, the engine reshuffles and keeps going, with no restart or visible seam.

## Technical approach

Every dancer's motion is built from precomputed per-dancer geometry (home position, facing, couple midpoint, orbit radius) and reused easing/interpolation helpers, so each of the ten calls is a self-contained function driven by a shared beat clock (126 BPM). Before any call was shipped, its geometry was verified numerically in Node.js — checking that dancers return exactly home, and that minimum spacing between dancers stays safely above collision distance — catching several real bugs along the way (mismatched partners, weave timing, transient collisions during turn-in/turn-out) before they ever reached the screen.

## Visual design

Dancers are built from simple primitive shapes in a shared base green, with each couple distinguished by its own colored body band (coral red, mustard gold, deep plum, warm cream). Three.js (r128) renders the scene locally — no CDN dependency — from a fixed camera position with scroll-to-zoom as the only control.

## Development path

The project moved through a series of incremental files (Step1 through Step5, then V6, V7, V8) as movements were added, refined, and corrected against real square-dance terminology and mechanics, before converging on the current perpetual, self-shuffling version.
