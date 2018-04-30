# Timothy Thomasson's Process Journal

***

## Entry #1: January 11, 2018.
The only project I have ever done and completed with Unity was from last year. I created about 400 different face models and  imported them into Unity. The 400 prefabs were randomly selected and swapped into the game object. Then I used a displacement shader from the Unity store on the Face object [DX11 Tessellation Displacement](https://www.assetstore.unity3d.com/en/#!/content/37322) and fed sound data from the computer's microphone into the amplitude parameter. So if someone made a noise, the randomly changing faces would get distorted...

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/Faces.png" width="318">
</p>


I am excited to get to know Unity more, as the real time processing afforded by a game engine really intrigues me. Esp. for making fast animations -- not having to wait hours upon hours to render things. 




## Entry #2: January 14, 2018.
Just finished completing the TANKS tutorial. Thought it was a very good overview of the process of creating a game like this -- esp. from the more back end standpoint; as the visuals, models, lighting etc was for the most part already complete. I am very new to using C# so I found I was occasionally just copying out exactly what was written without fully understanding -- so it was important for me to pause and try and read the code and figure out exactly what was trying to be achieved with each segment. I also really liked the ''tank (thank) you'' jokes. I am excited to play around with the game and already have a few ideas.

I have the idea of making tanks but with Age of Empires monks. Both monks would start out with low HP and whoever healed the other monk fastest would win. Wouldn't really be subverting the core gameplay in any way except Instead of killing your opponent you would be healing them. 
 
<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/monk.png" width="98">
</p>

To try and reach some semblance of a modified game quickly, I decided to play around with the colour scheme a bit. 

💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 💅🏻 

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/pinkTank.JPG" width="518">
</p>

## Entry #3: January 18, 2018.
Making the reference pages made me think of ways cinematic techniques can be integrated into a game. I like the idea of somehow making a game with the 'Zolly effect'. Maybe a dramatic Tanks game where the Zolly shot would be queued with dramatic music. -- not sure how this can work itself into gameplay...or if it even has to. I find the interaction / gameplay aspect hard to work with, maybe it doesn't even have to be present at all. 
 

## Entry #4: January 20, 2018.
For my first more substantial change I am thinking of making a 'data mosh' Tank game. I am not sure if this fits into the camera / lighting component however. Maybe it is a broken camera? Maybe it is exploring digital camera techniques as opposed to film and the sort of compressions and glitches that can be formulated as a result.  [Example / Inspiration](https://www.youtube.com/watch?v=Kj_-33PBvew&t=1s)


Also, i am messing around with Kaleidoscopic effects.. 

## Entry #5: January 22, 2018.
During class I am trying to develop more concretized ideas. I feel as though I have a bunch of scraps of different ideas, but I would like to have one more developed and strong concept to work on in the next weeks. Right now my kaleidoscope project is about thinking of the camera in more of its abstract visual capabilities rather than just a function of game-play. It then subverts the traditional functionality of camera to favor game-play and throws the entire need for game-play out the window -- and now it is just serving a visual purpose. 

## Entry #5: January 28, 2018.

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/KaleidoTanksfour.JPG" width="518">
</p>

I am now about 75% finished adding controls to affect the fragmentation (repeat, offset, roll & symmetry) of the Kaleidoscopic effect in my "(Kaelido) Tanks" remix....however:  

When thinking of Camera and lighting the first thing that comes to mind (and stays there) is cinema. I can't seem to breach this idea of making something more cinematic than the Kaleidoscope Tanks prototype. Therefore, I am going to take a big turn in the development of this project and build upon a new idea that came to mind. I want to create a cinema, where Tanks are watching scenes from movies involving Tanks (James Bond, Indiana Jones, Saving Private Ryan, --Tanks 1980s--). The user will be able to cycle around different camera perspectives in the cinema. I am thinking of using the Cinemachine Unity add-on to seamlessly transition between shots. My project will involve the creation of assets, but I have started and it is going quite quickly in Blender -- Don't have to be overly detailed as the theater is dark and the Tanks already have a low poly aesthetic. A big aspect of the project will be the lighting.  I want the images from the virtual movie projection to illuminate the cinema environment. This is very important in creating the proper ambiance of the movie theater. To do this i need to get a movie texture into the emission of the material? Also read something about dynamic global illumination for video texture ($85) but there is probably another method to get this effect.  

I think overall this will yield a more interesting project than Kaleidoscope Tanks as it might instantiates a social political commentary regarding the kinds of content we consume -- Tanks watching tanks blow up tanks etc -- rather than just an analysis of the role the camera plays in games -- specifically its adherence to the need of creating a smooth game-play experience. 


## Entry #6: January 29, 2018.
Realtime GI test
<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/GI_test.png" width="518">
</p>

## Entry #7: February 4, 2018.
I have now completed the full prototype of my 'Tank Cinema' game or 'Tanks watching Tanks Blow Up Tanks'. 
The biggest thing technically I wanted to accomplish in the lighting department for this project was to fully capture the complexity of light in a cinema / movie theater environment -- specifically how the light illuminates the surroundings -- changing the colours of the objects etc. To do this i got real time global illumination to work by baking the light to all (most) of the objects and feeding the video texture into the emission property of the screen's material each frame. Also, I wanted to have volumetric light so that the beam of light from the projection was evident. I then made a flickering animation for the projection beam.  The most important / beautiful quality of light is not the light itself, but rather how it interacts with its surroundings and objects. This is why I felt it was necessary to add a sand material to the ground of the desert -- so you can see the light as it falls in the cracks of the dunes. 

For the camera, I debated having the player be able to control on of the tanks, and join in as an audience member. -- I tried this out and it felt sort of gimmicky - or seemed to lose immersion or the almost "fly on the wall" ethos I was going for. I decided to also not let the player have a free flying camera -- instead only letting them choose from very carefully placed camera positions i thought looked good. 

I never ended up using Cinemachine (however this interests me as Id like to make animated films/cinematics in Unity). For the movement i created a bunch of empty game objects and positioned them where I wanted. Then, when a key is pressed the cameras current position is linearly interpolated to the position of the corresponding game object. 

For the Final version I would like to: Fix lag issues...keeps going out of sync. Edit the video footage so that there are no humans, only tanks. Add slight camera movement mapped to the position of the mouse (subtle). Add fading at beginning with Title/ instructions. 

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/TankCinemaThree.JPG" width="818">
</p>

## Entry #8: February 8, 2018.
I am thinking of ideas for the sound prototype now. 
- I like the idea of having something very ambient. -- filmic
- using 3D qualities of sound in Unity. 
- use AI tanks, each with a classical sound attached - then as they  move around the sounds mix etc. 
- using the Doppler effect to an extreme - so you only hear high pitched whiz sounds

## Entry #9: February 11, 2018.
I have finished my rough prototype for the sound project iteration now. because of my desire to make use of Unities 3D sound capabilities I thought of an installation I saw in Edmonton a looong time ago by Janet Cardiff titled 'The 40 Part Motet'. It is composed of 40 speakers -- each playing a different male voice -- each voice harmonizes to come together to form a complex piece. The 40 speakers are arranged in an oval and you can walk around and examine the emitted sound from each one. For my prototype I wanted to put the audio listener on the shell of the tank. This creates an odd disorienting sense of sound and space as now your only way to hear is through something disconnected from the its source and always in motion -- and eventually dies. Right now, each speaker is playing the same classical song, i am thinking of ways to push it further. Each speaker will have to have its own harmony, maybe the shell moves slowly ..etc 

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/JanetCardiff.jpg">
</p>

## Entry #10: February 19, 2018.
Now having a problem where I've realized Unity only really supports one audio listener at a time... each time you shoot it only listens to the new one so the layering effect i want isn't actually being achieved. A feature people have been asking for (https://feedback.unity3d.com/suggestions/audio-audio-layers-and-multiple)


## Entry #11: February 23, 2018.
Purchased this add on: https://assetstore.unity.com/packages/tools/audio/split-screen-audio-23584. I am hoping I will be able to mix sounds from multiple audio listeners with this.. I am also having trouble deciding whether or not to have more classical music similar to Janet Cardiff's work or if I should reconfigure it to a more abstract soundscape with different electric / synthetic sounds. I am experimenting with sampling clips from my roommates synthesizer and downloading tracks from freesound.org etc. Maybe a combination of the original classical music mixed with an abstracted electric soundscape.

## Entry #13: February 26, 2018. 
I am now done my sound prototype -- 'The 1000 Part Motet'. "Inspired by Janet Cardiff's 'The Forty Part Motet' my prototype aims to examine the sonic spatial capabilities of Unity. The speakers in the game each have an audio source attached to them emitting different sounds." I ended up using mostly electronic sounds but thought it was interesting to have a feint classic score placed at one of the speakers that is only occasionally noticeable. I struggled with thinking of how much freedom to give the player -- can they go infinitely down the corridor of speakers? if so, how will they get back? Will the camera follow them? I ended up, for the time being, adding an 'invisible barrier' to prevent the players from travelling too far down the corridor. I think this may be a temporary fix as I am not 100% satisfied by the result. I like the idea of letting players travel down to the end and shoot back in the opposite direction. Or maybe the corridor of speakers goes on infinitely.. Something seemed too static about having the camera at such a locked position. To fix this I added the handheld camera script from Unity to the camera to give it a subtle sway. I couldent get the 'split screen' audio add-on scripts to work... but it seems OK if the audio mixing is sort of faked -- by adjusting the levels of each speaker and distances -- this is something i have to do more of going further -- tweaking it more and more. 

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/Sound3.JPG" width="818">
</p>

## Entry #14: March 2nd, 2018. 

I am now thinking of Ideas for the 3D Object prototype. I like the idea of somehow using very different 3D models together in the same scene together -- randomly.  Maybe we will infer narratives when two models are put next to one another.  Having a toilet next to a stop sign for instance... Right now I am using my rooms I am doing for Project Studio as a placeholder -- I dont know if Tanks will transition well to this type of environment. I am also thinking however, that it could be interesting to have an AI smashing into all the objects in the rooms.... I thought of making a film a while back in Blender where I take a tonne of different models from the internet and combine them with different pre-made animation armatures (walking, dancing, sitting, running) and trying to combine them together. So the model of the tea pot for instance would try and interpret the running animation. This possibly could also be done in Unity except procedurally -- so, randomly selecting a model and then an animation to pair it with... might be less choreographed and detailed however. 

## Entry #15: March 4th, 2018. 

For this prototype I am working on displaying procedurally generated / randomized environments. I will create a large bank of free assets from the Unity store and sites like turbo squid. No objects are off limits -- characters, props etc. Initially I liked the idea of creating these room scenes that get generated and the camera pans to view each one -- like peering into an infinitely large apartment building cut in half. However, I am thinking of transitioning this idea to an infinitely large desert landscape -- and random 3D objects from this bank get placed out of view as you move around the space. Hopefully will create strange imagery placing completely unrelated models together -- also brings into question the idea of usage and appropriation with regards to using peoples work from across the internet and combining it together in an out of context and non-conventional way.

## Entry #16: March 9th, 2018. :dizzy:

I haven't had a chance to work on this at all with all the assigned work i needed to get done for 3D II............................. hopefully I will manage to get some of the environments done and graphical things done so I can get help with the code on Monday and throughout the week.


## Entry #17: March 13th, 2018.

I have been working on making the domestic room-like environments but i don't think it really fits well with my other Tanks games...I am now trying to build a desert scene -- with the same concepts I was trying to do in the rooms --> appropriation, re-usage / free-usage by making a scene with random models of the internet. Hopefully a procedurally generated infinite desert scene.... 

## Entry #18: March 15th, 2018.
I have been trying to rework the environment in my sound prototype into the desert scene I want to create for this 3D prototype...however, I am getting these weird (but kind of cool) glitchy effects where it dosen't seem to be re-drawing the previous frames correctly and displaying these weird wireframe artifacts... I think it has something to do with working between my Windows laptop and the Macs at school.

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/Screen%20Shot%202018-03-19%20at%207.45.27%20PM.png">
</p>

## Entry #19: March 27th, 2018.
I havent worked on this project much lately... I have been working with Unity non stop however doing my final project for Project Studio II. I am thinking of ways I can release Tanks games ... maybe separate or as a complete package with a menu to navigate between each game?

## Entry #20: April 2nd, 2018.
I saw someone else's menu for their game and it inspired me to try and combine all three games together into a complete package....I like the idea of have a menu system / maybe designing n interesting environment for the menu to exist in. 

<p align="center">
  <img src="https://github.com/TimothyThomasson/CART415/blob/master/Journal%20Images/Screen%20Shot%202018-04-18%20at%208.04.07%20PM.png">
</p>

## Entry #21: April 9th, 2018.
I am having loads of trouble combining all my games into one at this point. I will just work on them individually for now and work on other projects, and then last minute I will try and combine them all together into one cohesive project with a menu system ... hopefully. 

## Entry #21: April 19th, 2018.
Over this semester I have utilized Unity more than every before, both with this Tanks project and in other classes -- most notably my Project Studio class. I have discovered it not only for its interactive capabilities but also as an animated film-making tool -- a [real-time sandbox](https://www.theverge.com/2017/10/4/16409734/unity-neill-blomkamp-oats-studios-mirror-cinemachine-short-film). I have created 3D animations using off-line/non real time renderers like Blender cycles and I always found there was something very unintuitive about meticulously creating a 3D world only for it to be rendered out into a series of images (frames) that you later composite into a film. With Unity it feels more natural -- to create a real-time alive world that you can do whatever you like in -- create an animated film, a game, and interactive art piece etc. 

With this I have been researching a tonne into the graphical capabilities of Unity both in its current release and in future versions (Unity 2018). I am very interested now in pushing Unity into detailed and higher-end visual space to give projects a very cinematic feel & 'firstness'. In future Unity releases in the next few month there will be a new HD render pipeline that will handle realtime reflections and GI. This was demoed at GDC. With prospects of semi-photorealistic environments I am thinking of interesting ways to create surreal environments, animations, and generative environments / incorporating interaction. 

## Entry #22: April 24th CHANGE LOG
Lights & Camera: 
- Make Video Longer and include more 'tank films'.
- Fix sound at end (as the virtual film goes on for a while the audio goes away for some reason)
- Add UI elements to explain instructions 

Sound: 
- Move invisible barrier that is straight ahead much further back.
- Improved sound mixing --> esp. turning down wind sounds (from class feedback at presentation)
- More sounds added (more musical sounds)
- UI elements for instructions
- make sure there is actually 100 speakers so i can call it 100 part motet
- fixed so you cant be blown up or spun out of control when you accidentally 'shoot' yourself
- spot light above tank so it is seen as a performer
- slower tank movment

3D Objects: 
- Add more unusual objects. 
- fix issue where many of the objects are spawning underneath the desert floor and end up falling forever. 
- have objects spawn appropriately -- before they only were created in tightly packed clusters.
- UI elements for instructions
- some objects blow in wind like tumble weed

## Entry #23: April 29th

**Title Screen:** I was very excited to create the title page / main menu because I found the idea of just going into Unity again with a completely blank canvas very creatively freeing. I didn't have a plan to create the main menu I just sort of created whatever came to mind in the moment. The music is the original song from the TANKS! tutorial only slowed down a tonne. I think the main menu ended up setting the tone that lasts throughout each iteration. 

**Cinema:** In the final version of the cinema project I fixed issues where the sound would go away after about 7 or 8 minutes. I also increased the length of the 'film' and added more clips in the montage. 


**Motet:** After the prototype phase I was unsure what to change. I knew I wanted more sounds, and more interesting sounds so I did added quite a few. I tried playing with having the camera follow the tank but the result was underwhelming so I decided to leave it at the static position. I hesitated leaving the 'invisible barrier' down the length of speakers where you can't pass, but without it, I found people would go to far and not be able to return back. 


**Model:** From my prototype, I knew the main thing this project was missing was more interesting models. In the final version I substantially increased the amount of different models that get instantiated randomly and got stranger objects to place around the desert. When this was complete it still felt a bit static. So I made objects blow in the wind on occasion. 


