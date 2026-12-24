# PoseReel Lite

A phone web app for watching posing and fitness clips: slow-mo, A–B loop, exact frame stepping,
a resizable frame gallery that stays on the player's frame, the desktop app's Adjust and Curves
looks (presets with a strength, exposure, contrast and more set by dragging a graph, one RGB curve, and a slider over the full-screen picture), a Clean switch that averages the grain out of paused dark frames and A–B loops (up to 30 s of 1080p at 30 fps), and saving stills or slowed-down videos with the look.

Everything runs in your browser. Videos are read straight from your phone and kept in the
browser's own storage on that phone. Nothing is uploaded anywhere: this site only serves the app's code.

## Reviewing slow motion

Open a video and tap **Precision** to play its real frames in order without sound.
It is available when the browser can decode the clip frame by frame. It starts off
each time you open a clip. Tap it again for ordinary playback with your previous
sound setting.

- Drag the speed slider for fine adjustments, or select a target in the fps menu.
  The menu estimates new pictures per second from the source timestamps. For
  example, a 120 fps video at ¼× targets 30 pictures per second.
- Use Set A and Set B, enable looping and press Play. Short ranges load into
  memory before playback. Longer ranges load in batches. If a frame is late,
  Precision holds the previous one, so playback can take longer than requested.
- Precision uses full-size decoded pictures with the current Look. It never
  invents intermediate frames. Clean still applies on pause. Playing a saved
  Clean loop switches to its own player. Video export uses the existing recorder.
