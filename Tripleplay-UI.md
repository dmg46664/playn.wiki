##UI Widget Layout (eg Menu Section):
TriplePlay uses PlayN’s API so make sure you’re familiar with the various rendering types before continuing.
( src: https://developers.google.com/playn/devguide/rendering )

The TriplePlay UI system is designed to provide standardized widgets and layouts for UI interaction, while preserving and utilizing PlayN’s game loop to achieve this goal. As such, the UI system will usually be kicked off as follows:
* Create a tripleplay.ui.Interface instance.
* Use this interface instance to create various root elements
* Add a number of tripleplay.ui.Group instances to the root as a hierarchy.
* Add various widgets as the lowest elements in the hierarchy.

##Understanding tripleplay.ui.Root :
The Root element represents the top of a discrete hierarchy and can be thought of similarly  to the RootPanel in GWT. The Root acts simlarly to the Group below in that it also operates with a provided Layout policy.

##Understanding tripleplay.ui.Interface :
The interface object is needed to marshal all the time related “events” of all the root panels it’s created and for all of their children. As such, it provides an Animator instance (refer to above) that all the sub elements will use for their animations(see tripleplay.ui.Menu for an example), and also provides a similar style Task mechanism that elements can use to make use of the update-loop until such time as the Task completes.

Are you supposed to only create one interface? Ideally yes, but if you have separate parts of your PlayN game or have packaged a library to be used in other games that needed control of its own interface, then it's conceivable to have more.

##Understanding tripleplay.ui.Group :
As is described in the documentation, the Group element is used for containing other elements and laying them out according to a layout-policy.

##Understanding tripleplay.ui.Layout :
Layouts of any UI framework can be confusing, depending on your expectation, given other systems you may have used. Use the BoundaryDrawer.java tool (haven't yet posted it, it draws nested groups in different colours), to demonstrate how your code displays the Roots, Groups and different types of layers.

Tripleplay uses the Layout class to define a set of constraints (layout policy).
It then has a LayoutData which as far as I can tell is kind of an *instantiation* of a particular Layout which is responsible for computing the size of that element/group given it's context.

_?? How does preferredSize affect things ??_

_?? How does validation? computeSize()? layout()? affect things ??_

##Understanding tripleplay.ui.layout.AxisLayout :


##Making sense of Style, Styles and Stylesheet :
The styles mechanism in tripleplay is similar, but not exactly the same as CSS. Every property of an element that is considered a style of that element, is represented by an instance of the Style class. The sum collection of styles that happen to be set for an element is represented by an instance of Styles. A collection of Styles for various kinds of elements (or for various elements??) is represented by a Stylesheet. 

##Solving of the drawing over the Buttons instead of pressing the buttons:
I want the are size (width & height) of each button or of the layer-area, so I can have a fallsWithinMenu(args) method which perhaps takes in a Point (or Point2D... how will the Menu know what the point2D or the sketchguide canvas is and how to use it?) and uses some solution to see if the point (which represents a touchEvent) falls within the relevant area.
[Maybe use this guys solution?](http://stackoverflow.com/questions/8283264/how-to-perform-a-hittest-on-an-entity)
