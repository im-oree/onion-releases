# Onion changelog

## 25.0.1: Smoother video, better text
_2026-12-31_

Video is rebuilt for speed and exact frames, and text gets a new glow, per-word effects and wiggle.

### New

- **A new video system.** Dragging through a clip, playing it backwards and speed graphs now show the exact frame, on slower laptops too. It has its own video engine on Mac and Windows.
- **Effects on part of your text.** Put a glow, light sweep or any other effect on only the letters you choose.
- **Wiggle for text.** Make a word shake after it lifts or changes color, and choose when it stops.
- **Styles follow your selection.** Select a few letters and the whole Style tab applies to them, not just color.
- **Reset an effect.** One click puts an effect back to its defaults. Double-click a row to reset only that setting.
- **Hand tool in the Edit timeline.** Drag the timeline to move through it, and the ruler stays in step.

### Improved

- **Glow, shadow and stroke on text.** Much more realistic, far faster, and without banding.
- **The same shortcuts in Edit and Motion.** Cut, trim, delete and the rest now work alike in both.
- **Text you edit keeps its styles.** Colors and effects stay on their words when you type around them.
- **Your files stay where they are.** Imported media is linked instead of copied, so projects stay small. Collect Files still gathers everything in one place, and Preferences, Import & Proxies brings back copying.
- **Setup ends on Home.** "Set it up for me" no longer opens a project you did not ask for.

### Fixed

- Glow on 3D text no longer covers the letters or stops at the text box, and it stays bright inside precomps.
- 3D text with an effect inside a precomp no longer shows a second, plain copy.
- Gradients run across the whole text, and underlines line up.
- Stroke settings reach every letter, and stay when text goes from 3D back to 2D.
- Undo now works after trimming in Motion.
- Preferences no longer go back to their defaults on some computers.

## 25.0.0+rev.3: Chroma key fix
_2026-12-31_

Chroma key removes the green screen again.

### Fixed

- **Chroma key.** It kept the screen and removed everything else. Now the color you pick goes, along with its creases and shadows, and the subject stays.
- **Picking the key color.** The picker now shows the original footage while you pick, so it reads the real screen color instead of the faded one.
- **Clean up edge.** It only takes the screen's color off the subject. It used to drain color from the whole picture.
- **Primatte Key.** Fixed the same way.

## 25.0.0+rev.2: Windows error message fix
_2026-12-31_

Stops the error message that kept coming back on Windows, even with Onion closed.

### Fixed

- Windows no longer shows "A JavaScript error occurred in the main process" every few hours. Onion's own background update check caused it. Your projects were never affected.
- Updates now arrive on Windows while Onion is closed, as they already did on Mac.
- Uninstalling Onion on Windows now also removes its background update check.

## 25.0.0+rev.1: Animation speed fix
_2026-12-29_

A quick fix for PCs where everything in Onion moved far too fast.

### Fixed

- Animations, transitions and loading spinners no longer race on PCs where Windows has "Animation effects" turned off.
- Effect previews now play at the effect's real speed.

## 25.0.0: The first Onion
_2026-12-25_

Onion is a motion graphics and video editing app for Mac, Windows and Linux. This is the first release.

### New

- **Motion and Edit in one app.** Build animations with layers and keyframes, or cut clips on an edit timeline, in the same project.
- **3D layers.** Extruded text, lights, cameras, models, and glass and cinematic materials.
- **Effects and presets.** Glows, distortions, transitions and motion blur, with presets that work the way they do in After Effects.
- **After Effects projects.** Open an .aep file and keep working on it.
- **Tracking and cutouts.** Point, planar and camera tracking, Roto Brush and background removal, all on your own computer.
- **Works with AI agents.** Let Claude or another MCP client build and edit your project with you.
- **Automatic updates.** Onion downloads only the parts that changed. They are in place the next time you open it, and it never closes by itself.
- **Tell us.** Report a bug or send feedback from the Help menu. No account needed.

### Known issues

- On a Mac, macOS asks you to confirm the first launch: open System Settings, Privacy & Security, then choose Open Anyway.
- Making images with AI needs a Mac with Apple silicon (M1 or newer).
- Windows may show a blue notice on the first launch. Choose More info, then Run anyway.
