Documentation is horribly sparse at present, in keeping with the extremely time-dependent nature of the code.

Five second summary until I get around to updating it with something meaningful:
* Import your music into audacity
* Work out an approximate time signature by searching for the song BPM on the web.
* Create a new click track with that BPM.
* Scroll through the music, play at points, work out whether the BPM is slow or fast.
* Increase/decrease BPM of the click track until your click track matches the actual beats of the music.
* Feed that BPM value into the Generate code, to create a baseline track.
* (Potentially double/quadruple the BPM if you need more light-modification points between major beats).
* Modify the track using your favourite editor. 1 to turn a light on, 0 to turn it off, - to leave it unchanged.
* Test with the player - by default it will run in simulation mode, and print representations of the light state to the console, while playing the audio.
* When you're ready to test live, run the player with in 'live' mode. See commandline usage details when you run the script.