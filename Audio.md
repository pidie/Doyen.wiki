# Audio
With a variety of sounds coming from a potential variety of places, audio is something that needs to be organized. Thankfully, we have a system in place that does just that! By the end of this article, you should have a decent grasp on just how to begin working with the Audio system we've set up.

For this section, I'm going to assume you understand the basics of how audio works in Unity. If you don't, I recommend looking into how the [`AudioSource`](https://docs.unity3d.com/ScriptReference/AudioSource.html), [`AudioListener`](https://docs.unity3d.com/ScriptReference/AudioListener.html), and [`AudioClip`](https://docs.unity3d.com/ScriptReference/AudioClip.html) components work before continuing. [Here](https://www.youtube.com/watch?v=_UI3HS_H-Xc) is a nice tutorial to get you started!

**Please bear in mind: No more than _32_ sounds can be active at the same time!**

## Mixer
The most important piece to understand first is the Mixer. It's been organized into a series of sub-channels (or "groups" as Unity likes to call them) that allow us to control every aspect of the environment from a development and end-user approach.

### Master
The Master channel is exactly what you think it is - it controls the volume of everything! Good for when you need to pay attention to RL, but still want to hear the game through your headphones. It's a sad day when the volume here is set to 0 :(

### Music
The Music channel controls the music. It comes with an _Attenuation_ filter which controls volume, and a _Lowpass_ filter that is used to cut out the high end waves. This is taken advantage of, for example, when the player opens the Inventory Screen or the Item Radial.

### SFX
This is the SFX Master channel. SFX as a whole is broken down into further sub-channels. allowing sound and level designers to tweak to their hearts' content.

### Interaction
This channel is used when the player interacts with an item, such as picking up an ingredient, swinging a weapon, or knocking on a door. Typically, this channel will be populated with one shots.

### Ambient
The Ambient channel is used to control the ambient background noise of a scene. `AudioSource` components will be attached to a `GameObject` within the scene and passed into the `AudioManager` to play.

### Player
This channel houses the sounds that come from the player. This could be the player's footsteps, panting, grunting, or laughing. Like the Interaction channel, this one will be comprised almost exclusively of one shots.

### UI
This channel controls sounds made by the user interface, such as button clicks, level-up alerts, or beeping health meters.

## AudioManager
The `AudioManager` component controls the `AudioSource` components within a scene. It stores a `Sound[]` array, which contains information relevant to `AudioSource`. On `Awake`, an `AudioSource` is generated for each `Sound` in the array. Using the `onPlaySound` delegate, any of the new generated `AudioSource` components can be accessed and played from anywhere within the code. The `onPlaySoundFromAudioSource` delegate can be used to pass in an `AudioSource` to be played.

The contents of the `Sound[]` array should be effects that will be used in every scene. This would include sounds made by the player, sounds related to the UI or character progression, or frequently used environmental sounds, such as footsteps.

## Sound
A sound is a class that stores data for use in an `AudioSource`. 