This section deals with the creation of custom ScreenViews that define interactive, localizable assets, created in the Flash IDE. To see how Screens are brought into your App, take a look at [[ScreenLists and Routing]], elsewhere in this Wiki.

## What's a Screen?

There are two ways to look at a Screen:

1. A Screen is a collection of DisplayObjects in an FLA file, nested inside a MovieClip that sits on the FLA's main timeline. Screens are identified by the MovieClip's unique instance name, which is defined in Flash.

2. A Screen is a custom Kestrel class that extends `com.zeitguys.mobile.app.view.ScreenView` and defines functionality and assets using `ScreenView`'s hooks and `AssetView` implementations.

Both are accurate, in the context of a Kestrel app. The first definition is covered in [[ScreenLists and Routing]] where we talk about how Screens are created in Flash and brought into the app using the app's `ScreenList`.

In this section, we talk about extending `ScreenView` to define the behaviour and child views (`AssetView` implementations) that make each Screen unique.

## ScreenView "hooks"

`ScreenView`