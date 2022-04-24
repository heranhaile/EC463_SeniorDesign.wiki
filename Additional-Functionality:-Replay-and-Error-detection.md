# Replay







    Whenever an AV player is created for a node, we add that player to a playerDict that is set up to be a dictionary of AV players. When the same image is tracked again, the app captures it with the ARImageAnchor, and the player dictionary searches for a previously created AV player that contains the same name as the reference image to that anchor. Then, the player resets the video to its starting time and replays it.

# Error Detection

    In the most recent app version, in coping with the app's random crash issues, we add an error prevention mechanism that basically detects an error and resets the app’s image tracking. Moreover, if the error is caused by the device’s compass calibration* not being set up, the app would adjust its scene coordinate system, specifically the y-axis, based on the direction of gravity, as shown in the flow chart. 

*Note: When we run an AR session configuration, ARKit creates a 3D coordinate system based on the position and orientation of the device itself (the worldAlignment of AR content). So if compass calibration is turned off on a device, the app will most certainly run into issues detecting and showing AR objects.