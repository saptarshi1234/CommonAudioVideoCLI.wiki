## CLI - take as input the file and optional flags…

- [x] Extract the audio using ffmpeg, and store it on local storage.
     - [x] Enable multiprocessing


- [x] Create a connection to the server and upload the file… Once the file is uploaded, create a VLC instance in rc-mode on localhost and queue the video.


- [ ] Request server to create a room or session and generate the invite link… print link to console and additionally have an option to generate qr code when asked.


- [x] Parse vlc logs in a child process and relay events like 'play' , 'pause' , 'seek' to the server through websocket connection.
**These features to control VLC player directly and brodcast its changes to the server are in addition to the features that will be present in the client web application... basically all the play/pause/seek features will be implemented in the web app itself and we expect users to use the second method more often than not**.


- [x] We also listen to the server for commands such as ‘play’, ‘pause’, ‘seek’, coming from the server (originating from client Web apps) and relay these to the vlc instance.



- [ ] **OPTIONAL**: When seeking a point in the player that has not yet been streamed to the clients, the clients will have to wait a few secs till the audio will be played , during which time, the video will go on playing…. Perhaps we could handle this by pausing the video playback till all the devices in the room are ready to play the audio…… 
A possible way to implement it would be for the client web app to send an event when it's buffering and another ‘clear’ event when all clear… The server stores the states of all the devices in the room and starts the video playback only when all devices are ready, and pauses if one or more devices are not.
We might keep this as an optional feature, enabling only if its asked for when the room is created (perhaps if the connection is poor).
