# The completion of the app is divided into the 3 major steps below.

## 1) Turn on the image recognition functionality in the app

    With the ARKit software development kit, we are able to set up an AR configuration that establishes a correspondence between the real world and the virtual 3D space created for our AR contents. We specifically chose the ARImageTrackingConfiguration, as it detects and tracks known 2D images in the camera view.
Now, to have the app recognize specific images, we need to define a reference image set variable and assign it to the configuration’s trackingImages property. After that, create an AR Resource group inside of the AR assets folder, input selected images there, and have the reference images set variable trace into the assets folder for the images.
Once those steps are completed, start running an AR session with the configuration, and the app is able to recognize chosen images.

    ### Aside: Displaying the AR contents

    After setting up the image recognition capability, the next step is to create a new scene for the AR session to run on. Operated by SceneKit SDK, a SCNScene is a scene containing a hierarchy of nodes that represents different parts of our AR model. Once the scene variable is created, set this variable to the sceneview so the SwiftUI can display all the AR contents.

## 2) the app connects the reference images to our desired videos: use of ARAnchor

	Anchors are objects that specify the position and orientation of an item in the physical environment. After step 1, when running an AR session with the ARWorldTrackingConfiguration, ARKit is able to automatically detect the images we specified, create, and add an ARImageAnchor to the current session.
Next, the app is instructed to pass the reference image related to that ARImageAnchor into a function called createVideoNodeFor, which basically sets up the plane and node for the corresponding video. More details in the next step.

<img width="989" alt="Screen Shot 2022-03-25 at 7 53 35 PM" src="https://user-images.githubusercontent.com/48870166/164954981-b27ffa05-6970-4d89-8c0c-6763b893b42b.png">

Figure 1 Shown on the left are the videos. The AR Resources Folder along with the reference images are to the right. Notice that the image and its corresponding video retain the same name, which is helpful for the app to search for the corresponding video with the name of the reference image.

## 3) createVideoNodeFor: A function that applies an augmented reality layer onto the real world background for the corresponding video and plays it

    Before placing the video on the recognized image, we need to create a reference area in the virtual 3D space for the corresponding video to reside on. This area is called a SCNPlane. The function createVideoNodeFor takes charge of this and adjusts the plane’s geometry depending on the reference image, which is passed into the function in step 2.
Additionally, the function searches for the corresponding video inside of the app library with the image’s name (altered to be the same as the video name, as illustrated in Figure 1). When the video is retrieved, with the AVFoundation SDK, the function sets up an AVPlayer that controls the playback and timing of the corresponding video. Then it assigns the AV player to the plane’s “contents” and makes a SCNNode that takes the SCNPlane above as its geometry. 
    The plane controls the video’s shape and appearance, while the node controls the object of the video altogether.
Adding that SCNNode to the main scene node (mentioned in step 1) completes the video attaching process.

