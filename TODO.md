# TODO

## Future:
- Refactor renderer to more cleanly work with more abstracted render passes / render graph.
  This should aid in fixing water + prop rendering, props now appear on top of water.
- Break out common logic in glsl shaders to common `#import`:ed files.
- Camera is a mess of recording, player physics, controls, etc.
  Break out when we start implementing player logic properly.
- Prop LOD system?
- Clean up asset tools when they are closer to complete.
