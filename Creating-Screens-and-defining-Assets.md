This section deals with the creation of custom ScreenViews that define interactive, localizable assets, created in the Flash IDE. To see how Screens are brought into your App, take a look at [[ScreenLists and Routing]], elsewhere in this Wiki.

## What's a Screen?

There are two ways to look at a Screen:

1. A Screen is a collection of DisplayObjects in an FLA file, nested inside a MovieClip that sits on the FLA's main timeline. Screens are identified by the MovieClip's unique instance name, which is defined in Flash.

2. A Screen is a custom Kestrel class that extends `com.zeitguys.mobile.app.view.ScreenView` and defines functionality and assets using `ScreenView`'s hooks and `AssetView` implementations.

Both are accurate, in the context of a Kestrel app. The first definition is covered in [[ScreenLists and Routing]] where we talk about how Screens are created in Flash and brought into the app using the app's `ScreenList`.

In this section, we talk about extending `ScreenView` to define the behaviour and child views (`AssetView` implementations) that make each Screen unique.

## ScreenView "hooks"

`ScreenView` implements a number of methods that are called by your Kestrel app at various times in the lifecycle of the screen, including when the Screen:

* is first instantiated
* has been associated with a display list
* has been attached to the Stage
* has been switched to
* is ready to be localized
* has been transitioned to
* is activated
* is deactivated

These are important "milestones" in the lifetime of a Screen, and a thorough understanding of the "hooks" that are called at each of these milstones and how to use them is critical to properly using the framework (and avoiding issues, such as the dreaded "null object reference" runtime error!)

Following is a list of the hooks in the order they are called, along with a quick description of how they should be used.

> Not all hooks need to be used in every `ScreenView` subclass, indeed, only a handful are really used with any frequency. Some hooks are more 'internal' than others. The likelihood of a hook being useful can be guessed by the order of that hook in the `ScreenView` source code. It is a very good idea to dig into that source code and carefully study the inline comments there. I've done my best to comment every key hook very carefully.

1. *onClipLoaded*: very rarely used. The Screen's Bundle has been loaded and the MovieClip associated with this Screen has been assigned to _clip, but the clip may not yet be on any stage, so don't use any reference to stage here. *Called once only.*

2. *initStage*: rarely used. The Screen has just been added to stage, *possibly a long time before the screen is ever displayed or used*. This is NOT a good place to initialize the model, or do things that should happen _every time_ we (re)visit this screen, because init() will typically only be called ONCE. *Called once only.*

3. **defineAssets**: always used. The Screen has been added to the stage and it's time to connect all the DisplayObjects created in Flash with the AssetView classes that give them functionality. **This is where you define your AssetViews**. Nearly every Screen you create will have a unique collection of Assets that need to be connected to the Screen. This is the right place to do it. *Called once only.*

4. setupBeforeLocalize: sometimes used. This is called every time the Screen is switched to, *before* the localization phase. Use this method to setup things that the localizer needs to know about. *Called once per switch.*

5. localize: sometimes used. This is called during the localization phase, every time the Screen is switched to. It is rarely used directly, because typically it's the Screen's Assets that handle their own localization. Other than `defineModals`, this is the only place the ScreenView gets a reference to the `Localizer`, so use it wisely! Subclasses might use this if there is some conditional logic within the Screen that dynamically sets some text on screen Assets. Be sure to call `super.localize(localizer)` if you're overriding this method, so that assets and modals get localized. *Called once per switch.*

6. defineModals: sometimes used. This is where you define any Modals (alerts, dialog boxes) for this screen. If a group of Screens share the same set of modals, you might consider creating a superclass that those Screens subclass. This hook gets a reference to the `Localizer` so you can localize the text of your Modals. *Called once per switch.*

7. setupAfterLocalize: sometimes used. This is called right after the localization phase. If you have some conditional logic that depends on localized text. *Called once per switch.*

8. reset: sometimes used. This may or may not called once per switch, depending on the `reset` argument passed to `ScreenRouter.setScreen()`. Generally this defaults to `true` and so the Screen is "reset" once per switch, but this can be overridden to preserve state. *Maybe called once per switch.*

9. *onTransitionComplete*: rarely used. Called post-transition but prior to activation. If you are running any animations on the screen after the transition, but before activation, you may use `super.onTransitionComplete()` as your animation complete callback. *Called once per transition.*

10. **activate**: often used. Screen has finished transitioning and has been activated, or is being revived after a modal, or after being paused. Note that this could happen multiple times within one screen "session" if the app is shutdown or paused. **This is where you should add event listeners** for interactivity, start animations, etc. This is **not** a good place to initialize your Screen, or do anything processing-intensive. Consider `reset`, `setupBeforeLocalize` or `setupAfterLocalize` for once-per-session setups. Be sure to call super.activate() at the END of your override, or you won't get automatic asset activation. *Potentially called multiple times.* 

11. *resume*: sometimes used. Only called when coming back from `pause`. This hook calls `activate`, so you don't need to define the same behaviour twice, if it's something that should happen when the Screen is switched to *or* if the Screen is re-activated. *Potentially called multiple times.* 

12. *enterModal*: sometimes used. Called just before a Modal is displayed. Also calls `deactivate`, so only use for behaviour that's specific to the Modal state. *Called once per Modal invocation.*

13. *exitModal*: sometimes used. Only called when coming back from a Modal state. Also calls `activate`, so you don't need to define the same behaviour twice, if it's something that should happen when either the Screen is switched to *or* it's reactivated after a Modal. *Called once per Modal invocation.*

14. *pause*: sometimes used. Only called when app is paused due to app switching (like when a phone call is received). *Potentially called multiple times.* 

15. **deactivate**: often used. Called under various conditions: the app is paused, the app goes modal, the screen starts to transition out because of a router screen switch. **This is where you should unregister event listeners** that your Screen has registered against its Assets. *Potentially called multiple times.* 

16. *onTransitionOut*: sometimes used. Called *after* `deactivate` but before any Transition start. Assume all event listeners are killed, etc. *Called once per switch.*

## Registering Assets

Assets extend `AssetView`, and are registered with your Screen during the `defineAssets` phase (using the `defineAssets` hook). It's important to properly register Assets with the Screen so that the Screen can automatically localize, activate and deactivate the assets at the right times in the Screen's lifecycle.

Register assets with a Screen by calling `ScreenView.registerAsset()`, and passing it an `AssetView` instance.

In the example below, we have defined a Screen called `MainHomeScreen`, which extends `ScreenView`. We override the `defineAssets` method, so we can call `registerAsset()`, passing it a new `AssetView` instance:

```ActionScript3
package screens 
{
	import assets.MainStartButtons;
	import com.zeitguys.mobile.app.model.ScreenBundle;
	import com.zeitguys.mobile.app.view.asset.AssetView;
	import com.zeitguys.mobile.app.view.ScreenView;
	
	/**
	 * App main "Home" screen. Displayed every time the app is launched (except the very first time,
	 * where we display the "First Run" screen instead.
	 * 
	 * @author Tom Auger
	 */
	public class MainHomeScreen extends ScreenView {
		
		public function MainHomeScreen(clip:*, bundle:ScreenBundle=null) {
			super(clip, bundle);
			
		}
		
		override protected function defineAssets():void {
			registerAsset(new AssetView("settings_button"));
		}
	}
}
```

