Modals (a.k.a. "Dialog Boxes") in AppBase are implemented with the following structure:

-   App-specific modals extend ModalView

-   ModalFactory dishes out the correct ModalView

-   AppBase holds a single Modal at a time and is used to set the current Modal
    for the app.



Which API should I use?
-----------------------

If you are just interested in displaying Modals and responding to their
interactions, use the methods available within AppBase.

If you are changing the look / skin / visual construction of Modals to meet your
App requirements, extend ModalView, or one of its child views, such as
iOSModalView.

If you are creating a new set of Modals and wish to control which modal is
actually used based on the number of buttons requested, extend ModalFactory.

### Initializing ModalFactory

the current version of Kestrel requires your app to explicitly initialize ModalFactory, because the current ModalFactory implementation does not actually feature a modal UI. It is up to you to extend ModalFactory and implement a UI, presumably using the `AssetLoader` to load a SWF containing your modals UI (unless you're defining the look-and-feel of your modals directly within your main SWF), or possibly even constructing the modals themselves entirely from code (which is the plan for future versions of Kestrel).

`AppBase` features a `set modalFactory()` setter that you can use within the `initialize()` method to define your `ModalFactory` subclass and give your app global access to it. This trickles down to your `ScreenView`s etc, so don't forget this step (for now).

AppBase and ScreenView Methods
---------------

Your App can only have one active Modal at a time. When a Modal is active, the
screen is deactivated (automatically) via its
`deactivate()` method (all the Screen's AssetViews will also have their `deactivate()` method called. When the Modal is dismissed, the screen and assets are (re-)activated via their `activate()` methods.

When a Modal is active, the App's `isModal` property is `true`. Use this on
ScreenViews to ensure that you are not processing any interactive events while a
Modal has focus. `ScreenView`'s base `activate()` first does an `app.isModal` check, before calling `activateAssets()`, so you can be sure that any `activate()` overrides within your own `AssetViews` will only be called when there is no modal on the screen.


*Remember that you should be removing most of your event listeners on `deactivate()` anyway, so you may not need to do too much manual checking.*

`ScreenView` also includes two macro-methods `enterModal()` and `exitModal()`, which are called specifically when a Modal is invoked and dismissed. These methods in turn call `deactivate()` and `activate()` respectively, so any overrides must either call `activate` and `deactivate` themselves, or call `super()` at some point. These methods can be useful when you want your Screen to respond in a very specific way whenever a modal is invoked, that's separate from when `deactivate` or `activate` are invoked from some other event (such as switching to the screen, or bricking the app).

### Throwing a Modal (from AppBase)

```actionscript
public function setModal(modalText:String, ... modalArgs):void
```

Gets a Modal from the ModalFactory according to the `modalArgs` you specify (see below). Sets this Modal as the current dialog, clearing the previous dialog, if there was one already up.

The only required argument is `modalText`, which is a String of the text you wish the Modal to say. By default, Modals have a single button, labelled "OK", which dismisses the Modal when clicked.

```actionscript
public function set currentModal(modal:ModalView):void
```

If you have already defined a modal elsewhere, and have a reference to its `ModalView`, you can simply pass this reference to the `AppBase.currentModal` setter like this:

```actionscript
app.currentModal = myModal;
```

`ScreenViews` use this approach to invoke modals that have been defined earlier during the Localization Phase with `defineModals()`. *See `ScreenView.setModal()`*.


### Defining and Throwing Modals from ScreenView

`ScreenView` provides a number of helper methods designed to make it easier to:

* Pre-define the modals that could possibly appear on that Screen
* Localize your modal text and buttons using the Localizer
* Throw a modal by just providing the modal ID

Learning and using these convenience methods will make for simpler and easier to read code.

```actionscript
protected function defineModals(localizer:Localizer):void // Kestrel 2.0+
```

Starting in Kestrel 2.0, `defineModals()` will be available within the Localization Phase to provide a best-practices "hook" in which to define the modals that are available to a Screen.

Individual `ScreenViews` can define their modals here. If you have a set of modals that are common to the app or to a group of screens, you might consider creating a parent subclass of `ScreenView` that defines those modals this way, and which all relevant screens subclass.

`defineModals` has access to the Localizer, which itself defines an abstract method called `getModalComponentText()`. The signature for this is:

```actionscript
public function getModalComponentText(alertID:String, component:String):String
```

Like all Localizer methods, it is up to you to implement this method in your app by subclassing Localizer. Typically, Kestrel apps will use an XML file to define localized strings, so the job of this method would be to traverse your XML file and locate the relevant component text. You do not need to use this method, indeed, `ScreenView` itself does not call this method - but if you're planning on using the Localizer, you might as well employ it to localize your modals too, no?

```actionscript
public function addModal(id:String, bodyText:String = "", ... modalArgs):ModalView
```

This is the easiest way to pre-define your modals within the context of a Kestrel `ScreenView`. Refer to `ModalFactory.getModal()` for a more complete description of how the modal args work (or see below in this Wiki).

If you are using `addModal()` from within `ScreenView.defineModals()` you'll have a reference to the Localizer, so you have an opportunity to pass in pre-localized text for your modal in the bodyText (and button definition) arguments.


Using Modals in Your Kestrel App
--------------------------------
Currently, the default Modal implementation in Kestrel does not have any UI, so if you use the ModalFactory and ModalView as-is "out of the box", your app will enter `isModal` but there will not be any visible change on the screen (your traces will show a Modal has been created) and more dramatically, your screen's interactivity will suspend and you won't have any way to dismiss the modal and resume normal interactivity.

The very minimum you need to do is to subclass `ModalFactory` and override its `getModalClip()` method, that is used to locate/generate/select the DisplayObject that will be used as the UI for your modal.

Some implementations have the Modals as hidden layers on the Screen / stage itself, so you can pass the instance name of the modal clip.

Other implementation have the Modals as Library Items within the main SWF, in which case you would pass the ClassName (as a String) to `new ModalView()`.

Yet other implementations define all the modal UIs within an external SWF file, that would be loaded in at runtime.

```actionscript
protected function getModalClip(buttons:Vector.<ModalButtonData>):DisplayObjectContainer
```

`getModalClip` gets a reference to all the buttons defined in your call to `getModal()`. This allows you to send a different clip to the ModalView constructor, depending on the number of buttons. We see this in the native iOS implementation where 1- and 2-button Modals have a certain layout, whereas 3+ button modals (called "Action Sheets" in Apple parlance) have a vertical layout (at least as of iOS9, when this documentation was written).

### Mimimum UI Requirements

Whichever method you choose for instantiating your ModalView's UI, you will at the very least require a named DisplayObject instance for each button that you will be defining.

Default buttons are:

1. "ok"
2. "cancel"
3. "misc"

These are defined in the ModalView constants `BUTTON_OK`, `BUTTON_CANCEL`, `BUTTON_MISC`.

If you are only implementing 1-button modals (or default modals that have only 1 button) then you merely need to have a DisplayObject with an instance name of `ok` as a child of the DisplayObjectContainer that ends up getting passed / created by the ModalView.

Listening for Modal Events
--------------------------

There are two ways to listen for and respond to Modal events:

1.  Register an event listener against the App, listening for
    `EVENT_MODAL_DIALOG_CLOSED`. When responding to this event, query
    `app.selectedModalButton` to get the ID of the button that was clicked. This
    is a String, usually "ok", "cancel", "button_3", "button_4" etc.

2.  Provide a callback function in the `modalArgs` when defining the buttons as
    you request the Modal from the app.



The first method is probably the most familiar-feeling, though the second
approach is more direct and avoids having to query the ID of the clicked button
(unless you provide the same callback for two different buttons!).

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
// Method 1: Listen for app-wide event (this, from within a ScreenView)
app.setModal("OK", "Cancel");
app.addEventListener(AppBase.EVENT_MODAL_DIALOG_CLOSED, onModalClosed);

// ...
private function onModalClosed(event:Event):void {
        app.removeEventListener(AppBase.EVENT_MODAL_DIALOG_CLOSED,
            onModalClosed);

    switch (app.selectedModalButton){
        case ModalView.BUTTON_OK :
            // Handle OK pressed
            break;
        case ModalView.BUTTON_CANCEL :
            // Handle Cancel pressed
            break;
    }
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
// Method 2: Use callbacks (again, within a ScreenView)
app.setModal(onOKButtonPressed, onCancelButtonPressed);

// ...
private function onOKButtonPressed():void {
    // Handle OK pressed
}

private function onCancelButtonPressed():void {
    // Handle Cancel pressed
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Constructing the Modal Arguments
--------------------------------

If you inspect the constructor of `ModalView`, you will see that it accepts an
arguments called `buttons` which is a Vector of `ModalButtonData` elements. The
`ModalButtonData` value object has the following properties:

-   `id` - String (required): this is the "value" of the button and is returned
    when the button is clicked.

-   `label` - String: the actual text that is displayed on the button. This must
    be pre-localized.

-   `callback` - Function: an (optional) function that will be called as soon as
    the button is clicked.

-   `clip` - MovieClip: the on-screen interactive element that represents this
    button.



The `ModalFactory` takes care of assembling correct `ModalButtonData` items
while implementing a lot of clever business logic to help you write as little
code as possible for 90% of your use cases. There are three ways you can define
your Modal's list of buttons depending on how 'default' your button behaviour
needs to be. Further, these three methods can be completely mixed
interchangeably within your ModalFactory/AppBase `setModal()` call.



### Free Arguments

Simply provide a list of labels and callbacks and let the Factory do the rest.
Probably best explained with some examples:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
// Create a default Modal with one "OK" button:
app.setModal();

// Create a Modal with "Go" instead of "OK":
app.setModal("Go");

// Create a Modal with "OK" and "Cancel" buttons:
app.setModal("OK", "Cancel");
app.setModal(2); // Not yet implemented

// Create a Modal with "Yes" and "No" buttons:
app.setModal("Yes", "No");

// Create a Modal where clicking "OK" will call a custom callback:
app.setModal(onOKClickedCallback);

// Same thing, adding a "Cancel" button:
app.setModal("OK", onOKClickedCallback, "Cancel");

// Same thing:
app.setModal("OK", "Cancel", onOKClickedCallback);

// Same thing, but add a different callback for Cancel:
app.setModal(onOKClickedCallback, onCancelClickedCallback);

// Create a Modal with "Go" and "Cancel" buttons:
app.setModal("Go", onGoClickedCallback, onCancelClickedCallback);
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



As you can see, you can define your callbacks and labels in any order, as long
as they are aligned. In the last example, we provide more callbacks than labels,
so the default label is used. The first defined label is always aligned with
"OK" and the second with "Cancel". After that, button labels default to "Button
3", "Button 4", "Button 5" etc with their IDs being, respectively "button_3",
"button_4", "button_5".



If a label is provided, the id is a sanitized version of the label text. If no
label is provided, the default label / ID is used.



### Object Notation

For more control, and possibly greater clarity within your code, you may choose
Object notation, providing 1 Object per button, again aligning to the default
order of "OK" and "Cancel":

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
// Explicitly define a custom "OK" button
app.setModal({
    id: ModalView.BUTTON_OK,
    label: "Go!!!!",
    callback: onGoButtonClicked
});

// Add a default Cancel button...
app.setModal({
    id: ModalView.BUTTON_OK,
    label: "Go!!!!",
    callback: onGoButtonClicked
},
{
    id: ModalView.BUTTON_CANCEL
});


// Add a third button
app.setModal({
    id: ModalView.BUTTON_OK,
    label: "Go!!!!",
    callback: onGoButtonClicked
},
{
    id: ModalView.BUTTON_CANCEL
},
{
    id: "my_custom_button",
    label: "Maybe...",
    callback: onMaybeButtonClicked
});
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



### ModelButtonData

The most formal way of declaring your button behaviour is using the
`ModalButtonData` value object. This is certainly more verbose, but has the
added benefit of type checking, which might benefit debugging complex code.
However, there is much less "intelligence" around defaults, especially labels.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
// Define 3 buttons using ModalButtonData
app.setModal(
    new ModalButtonData(ModalView.BUTTON_OK, "Go!!!", onGoButtonClicked),
    new ModalButtonData(ModalView.BUTTON_CANCEL, "Cancel"),
    new ModalButtonData("my_custom_button", "Maybe...", onMaybeButtonClicked)
);
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~