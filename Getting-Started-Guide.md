# Importing the Framework

1. Download the latest version of the SDK from GitHub or clone the repository directly by excecuting 
	
	`git clone https://github.com/Adonit/JotTouchSDK.git`
	
	from the command line.

2. Open your project in Xcode
3. Select your Project in the Project Navigator and then choose Add Files to…

	![Add Framework](images/AddFramework.png)

4. Select the SDK's Framework. Make sure Copy Items if needed is checked. Then click Add.

	![Adding Framework](images/AddingFramework.png)

5. The SDK should now appear in the list of Linked Frameworks and Libraries

	![Framework Added](images/FrameworkAdded.png)

6. The SDK also requires three other iOS frameworks
	- CoreMotion
	- CoreBluetooth
	- SystemConfiguration

	Press the + button underneath the list of frameworks, and add these additional frameworks. After you are done, your list of Linked Frameworks should resemble the following.

	![Other Frameworks](images/OtherFrameworks.png)

7. Add two additional Other Linker Flags (ObjC and all_load) as shown below.

	![Linker Flags](images/LinkerFlags.png)

8. Be sure to include the SDK’s header file wherever you wish to use it within your application like so

	```objective-c
	#import <JotTouchSDK/JotTouchSDK.h>
	```	

# Importing the Bundle
If you're going to be using any part of the SDK's Connection and Settings UI, you'll also need to import the SDK's bundle into your application.

1. Select your Project in the Project Navigator and then choose Add Files to…

	![Add Bundle](images/AddFramework.png)
	
2. Select the SDK's bundle. Make sure Copy Items if needed is checked. Then click Add.

	![Adding Bundle](images/AddingBundle.png)

3. The bundle should now appear under the Copy Bundle Resources build step.

	![Bundle Added](images/BundleAdded.png)

# Installing Detailed Documentation
For complete documentation on the Jot Touch SDK:
 1. Download and uncompress this [docset](documentation/net.adonit.jottouchsdk.JotTouchSDK.docset.zip)
 2. Copy that docset to ~/Library/Developer/Shared/Documentation/DocSets
 3. Restart Xcode
 4. Open the 'Documentation and API Reference' window 