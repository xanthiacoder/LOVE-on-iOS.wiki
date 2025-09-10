### Setup
1. Following [Game Distribution](https://love2d.org/wiki/Game_Distribution)
2. Using LOVE 12.0 [dependencies](https://github.com/love2d/love-apple-dependencies) : [download](https://codeload.github.com/love2d/love-apple-dependencies/zip/refs/heads/main)
3. Check [LOVE Wiki](https://love2d.org/wiki/12.0) for changes from 11.5 to 12.0
4. Download LOVE 12.0 nightly build for testing on computers
> 1. Navigate to [GitHub Actions](https://github.com/love2d/love/actions)
> 2. Select the latest workflow run
> 3. Scroll down and download the artifacts for your OSes
### Discoveries
1. width, height, fullscreen in conf.lua settings seem to be ignored, always defaults to fullscreen
2. conf.lua settings that seem to work well are fullscreen=true, type="desktop"
3. When starting and only capturing single touch point from user, mouse is not detected. After 2 finger tap detected, mouse is detected and continues to track single touch point as mouse movement. 2 finger tap = mouse button 1 pressed.
### Touch Target Sizing
1. Using guideline 1cm x 1cm, [read more...](https://www.nngroup.com/articles/touch-target-size/)
