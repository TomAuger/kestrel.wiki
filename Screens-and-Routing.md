One of the biggest guiding principles behind Kestrel's design (and, in fact, the reason we created it in the first place), was the concept of "Screens", and how their construction is approached in Flash.

A "Screen" is a top-level View, that can contain any number of interactive Assets, as well as other, non-interactive Flash DisplayObjects. Screens are created in the Flash IDE, and can be built and designed by non-programmers who are familiar with the Flash interface.

Only one Screen can be seen at a time, except in the moments that a Screen may be transitioning to another Screen (depending on the kind of Transition you create). During those moments screens are "frozen", and aren't really available to your app anyway, so for the most part you should think of only one Screen being active at a time.

How you handle Screens is up to you and how you design your app flow. Kestrel is most useful to apps that have many screens, that the user moves through linearly or interactively, and much of the payload of the framework is dedicated to managing the transition between screens, their initialization, activation and deactivation.

## Screen Organization

Screens are created initially in Flash and brought into your app either in the main FLA that you compile, or in additional pre-compiled SWFs (called ScreenBundles) that are loaded in at runtime by the AssetLoader. A ScreenBundle is an FLA comprised of one or more Screens that is compiled to an SWF. Your app can leverage any number of ScreenBundles, or can simply consist of the main FLA.

Each Screen is contained in its own MovieClip that sits on the stage of its FLA on Frame 1.