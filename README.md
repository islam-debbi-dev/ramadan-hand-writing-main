# Ramadan Ink Studio

Gesture-based calligraphy in the browser using MediaPipe Hands.

## Use
1. Open `index.html` in a modern browser.
2. Allow camera access.
3. Use one of these to draw:
   - pinch (thumb + index)
   - hold `Shift`
4. Release pinch or `Shift` to move to the next stroke.

## Controls
- `Space` or `C`: clear canvas
- `Ctrl/Cmd + Z`: undo last stroke
- `Brush` slider: adjust stroke width
- `Ink` swatches: switch stroke color
- `Save PNG`: export drawing

## Notes
- Optimized for smooth real-time performance (incremental ink rendering + throttled hand inference).
- Works on desktop and mobile layouts.
