---
version: 25.0.0+rev.3
date: 2026-12-31
title: Chroma key fix
---

Chroma key removes the green screen again.

## Fixed

- **Chroma key.** It kept the screen and removed everything else. Now the color you pick goes, along with its creases and shadows, and the subject stays.
- **Picking the key color.** The picker now shows the original footage while you pick, so it reads the real screen color instead of the faded one.
- **Clean up edge.** It only takes the screen's color off the subject. It used to drain color from the whole picture.
- **Primatte Key.** Fixed the same way.
