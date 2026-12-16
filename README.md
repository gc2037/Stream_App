# Sidecast

A self-contained, responsive streaming-studio prototype. Open `index.html` in a browser to use the interface. Camera, microphone, and screen capture require browser permission and a secure context (HTTPS or localhost); screen capture is not available in every browser, particularly iOS browsers.

The studio can preview locally captured media, toggle a local live/offline state, copy or share a room URL, and use local chat. This single-file demo does not transmit video or chat to other devices: real multi-viewer streaming requires a signaling/media service and a deployed HTTPS origin. Room URLs open a viewer page that clearly indicates when it is waiting for a real stream.