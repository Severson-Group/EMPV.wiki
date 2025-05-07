# To fix:
- Fix timesyncing by using the timestamp value included in the AMDC logging packet
- Fix [AMDC Bug](https://github.com/Severson-Group/EMPV/issues/34)
- Fix bugs to do with asynchronous data collection
- Don't open sockets if variables don't exist
- [Fix data bleeding out the edges of window](https://github.com/Severson-Group/EMPV/issues/22)
- Fix dials being moved when covered by other windows
- Fix flickering of changing which windows on top



# To do:
- [Allow AMDC to stream more than four variables at a time](https://docs.amdc.dev/getting-started/user-guide/logging/streaming.html#performance)
- Button to automatically scale and set offsets for channels on the oscilloscope and orbit plots (using min and max values in the window)
- CSV export of orbit plot
- Add capture capabilities (start recording, stop recording for capturing an event)
- Add zooming with scroll wheel to all windows
- Light theme colours (especially data channel colours)
- Snap windows together when close (and resizing or moving)
- Editor window and analysis tools (csv export of all data)
- Allow windows to be renamed