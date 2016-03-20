# Welcome to the PlayN Community Wiki!

Please feel free to edit anything you like here if you feel it makes it better. I think you need a github account in order to edit, and then away you go :-)

I've always thought that documentation should be iterative and fun. [This is the best example of documentation I've seen on a complex topic](http://web.mit.edu/kerberos/dialogue.html). So feel free to add personality.

# Index

These sections should be listed by topic. It's intended to be a very long scrolling page, which is easier to navigate than many hidden subpages.

Here is also an index of the [official PlayN Wiki](https://code.google.com/p/playn/w/list).

## Simple Tasks

* [Changing Screensize](https://groups.google.com/forum/#!topic/playn/qY8m_HajJNw) [forum]
* [Loading custom resources](https://groups.google.com/forum/#!topic/playn/cEqoPl_bnU8) and a [discussion about storage](https://groups.google.com/forum/#!topic/playn/DHskt4xPboU) and [Autobean](https://groups.google.com/d/msg/playn/tEDmKP2DD5I/xlFXaPIQZGYJ) [forum]
* [Exiting the app](https://groups.google.com/forum/#!topic/playn/yVvEALcdOwQ) [forum] [more](https://groups.google.com/forum/#!searchin/playn/exit$20quit)
* [Loading custom fonts](http://stackoverflow.com/questions/10309227/for-playn-can-someone-provide-a-simple-code-example-showing-how-to-load-a-font) [stackoverflow]

## GameLoop/Layers advice

* [Game Loop Explanation](https://code.google.com/p/playn/wiki/GameLoop) before the Clock was added [official]
* [Game.Default and Clock](https://groups.google.com/forum/#!topic/playn/618W27Ia-s4) when the Clock was added [forum] Just note that the updateRate taken by Game.Default is really an updateInterval and its units are in milliseconds, not a rate in times per second.
* [Efficient update strategy](https://groups.google.com/forum/#!topic/playn/KSk-d3kgvk4) [forum]
* [Sprite Sheets](https://groups.google.com/forum/#!topic/playn/XDehpNYdxfg) [forum]
* [This answer explains efficient rendering](http://stackoverflow.com/questions/14727250/playn-webgl-perfomance-for-canvas/15282609#15282609), make sure you understand the [performance test](http://samskivert.com/playn/perf-test/) mentioned in the comments, for which clicking on the stats pane increases the stress. [stackoverflow]
* [Optimising ImmediateLayer drawing on Android for HTC desire](http://stackoverflow.com/questions/11779919/low-framerate-on-android-using-immediatelayer-and-weird-playn-log-message) [stackoverflow].
* [Understanding 2 thread rendering for game development on android in general](http://stackoverflow.com/questions/14077403/android-game-loop-vs-updating-in-the-rendering-thread). Not PlayN specific [stackoverflow]
* [History of smooth/fluent framerate issues](https://groups.google.com/forum/#!searchin/playn/scroll$20smooth/playn/qWbHNGzsDTs/NhWcdBWk7xAJ) [forum]

## TriplePlay, and layout issues.

![I am the great cornholio](https://github.com/dmg46664/playn/wiki/cornholio.jpg)

* [Tripleplay Animator Guide](https://github.com/dmg46664/playn/wiki/Tripleplay-Animator-Guide), basically you shouldn't be writing your own scheduler. [guide]
* [Tripleplay UI](https://github.com/dmg46664/playn/wiki/Tripleplay-UI), this guide is a work in progress. [guide]
* [Multi font layouts](https://groups.google.com/forum/#!topic/playn/zcHm4rztKmo), and [source](https://gist.github.com/davidjurgens/6457046). [forum]
* Animating widgets with [Migraine and MigLayout](https://github.com/dmg46664/migraine) [link]
* [Image scaling with UI](https://groups.google.com/d/msg/playn/GmD33dFGD60/Qb2ctTPmo4UJ) [forum]

## Physics

* [Box2D to use JBox2D](https://groups.google.com/forum/#!searchin/playn/box2d/playn/FSL-tGPuKsE/r8dey4MQJNcJ)
* [Pea sample code](https://github.com/playn/playn-samples/blob/master/physics/core/src/main/java/physics/core/entities/Pea.java) and [PeaWorld|https://github.com/playn/playn-samples/blob/master/physics/core/src/main/java/physics/core/PeaWorld.java]. Note that unit of box2d expects is seconds. Millis will render your simulation static with incorrect levels of linear dampening.

## Open GL

* [GLShader](https://github.com/dmg46664/playn/wiki/GLShader), understanding how to do some of your own gl drawing within the PlayN framework [guide]

##HTML/GWT

* [Speeding up javascript compile times for GWT](http://www.gamefromscratch.com/post/2013/10/07/Speeding-up-GWT-compilation-speeds-in-a-LibGDX-project.aspx) [libgdx article]

Gotchas
* [Cookies must be enabled to run playn](https://groups.google.com/forum/#!topic/playn/cTICCSs-qCg)

##Sound

* [Sound management problems](https://groups.google.com/forum/#!topic/playn/ELJDgcuzT4Y) [forum]

##iOS

* [Alternatives to Xamarin](https://groups.google.com/forum/#!topic/playn/XIaXu7wouD4) [forum]
* [iOS Achievements](https://groups.google.com/forum/#!topic/playn/yq9hCKWoDwg) [forum]
* [Flurry integration](https://groups.google.com/forum/#!topic/playn/ltXaat-Qwr4) [forum]

##AppEngine

* [App engine deployment - jar too big](https://groups.google.com/forum/#!topic/playn/6P3K_Z3_MC8) [forum]

##Tools

* [flump](http://threerings.github.io/flump/), flash based animation framework [link]
* [flumpkit](https://github.com/dmg46664/flumpkit), flump tools for blender and gimp [link]
* [parse.com api](https://groups.google.com/forum/#!topic/playn/GVZSM3wSXNI) [forum]

##Resources

* [FontAwesome](http://fortawesome.github.io/Font-Awesome/). Free icons for use in your game.

##Helpful articles

* [Summary of java gaming libraries in the playn ecosystem](http://paulgestwicki.blogspot.com/2013/06/helpful-java-libraries-notes-from-my.html) [blog]
* [Discussion about game design choices, especially about entity systems](https://groups.google.com/forum/#!topic/playn/hnDiZUOruek) [forum]

##Open Issues
* [PlayN Issues](https://github.com/threerings/playn/issues?page=1&state=open)