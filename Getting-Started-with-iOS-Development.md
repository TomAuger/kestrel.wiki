This tutorial is a work-in-progress that will walk you through the very minimal steps you will need to take in order to get an app up and running using Flash CC and Kestrel.

### Additional Tools
While technically you don't need anything other than Flash CC and an Apple Developer account to get started, we recommend at least the following for smoother development:

* An ActionScript 3 IDE, such as FlshDevelop
* An actual iDevice (iPad, iPod or iPhone) so you can test as you go!

## Setting Up

The following is NOT required, but we recommend a similar structure when setting up:

### Creating your base FLA file

### Linking in Kestrel, your main entry point and any libraries

### Setting up your Apple publishing targets

## Subclassing AppBase

Once you're all set up with your directory structure and your Apple certificates, and you're ready to go, it's time to create your main document class. This will be the main entry point, and this is where you basically tell Flash that you're running a Kestrel application.

If you have the same directory structure as described in "Setting Up" (above) you should have a `src` folder. Create a new class inside this folder, and have it extend `AppBase` (`com.zeitguys.mobile.app.AppBase`).

``` ActionScript3
package 
{
	import com.zeitguys.mobile.app.AppBase;
	
	/**
	 * My awesome Kestrel app Main entry point.
	 * 
	 * @author Tom Auger
	 */
	public class App extends AppBase {
		public function App() {
			super();
		}
	}
}
```

Set this up as your Document Class in the ActionScript settings inside Flash CC.