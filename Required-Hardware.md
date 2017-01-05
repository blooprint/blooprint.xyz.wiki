#whiteboard - camera - projector

 - **whiteboard** - some basic anti-glare surface
 - **camera** - we're using a 12MP Android Camera with ADB control
 - **projector** - make sure it's at least equal to the camera resolution

##Projector lamp shutter

Purpose: instantaneous lamp toggle/reverse flash on whiteboard for camera capture to eliminate whiteboard reflection

 - **desired product** - internal electrical control of lamp ballast in the projector. Lamp should be LED
 - **intermediate** (optional) - Raspberry Pi for stepper motor flap automation
 - **current** - cardboard light-blocking flap with pull string

##Assembly

Whiteboard on tabletop face upward. Project image on whiteboard from above estimated 3ft from whiteboard surface. Recommend surround/back-lighting for whiteboard visibility for capture. Of course, assembly orientation is preferential. This project started with literal blueprinting in mind, so the face-up orientation is to cater to traditional engineering teams. Camera and projector remain untouched by user at all times.

Bear with me, Model 1's prototype is a whole workstation, but there's plenty of room for increasing hardware beauty.

Hardware orientation doesn't require the whiteboard to be face up from a tabletop surface.  A wall-oriented whiteboard will work just as well.

###Future considerations:

The blooprint camera could be personal handheld cameras.  This would require the [Blooprint-API](https://github.com/blooprint/blooprint-api) `calibration` event to run every camera capture instead of once proceeding a string of `bloop/erase` captures.  **We then wouldn't have to worry about a dedicated [camera capture application](https://github.com/blooprint/blooprint-camera) considering the focus of the camera would absolutely be different from capture to capture**.

We could also run the API `calibration` even at each `bloop/erase` event even for the stationary camera to entirely eliminate the need for a dedicated camera application that eliminates autofocus.