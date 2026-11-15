Reimplementation (PPC): In Progress (2026-11-04)

The source is now compiling for both Intel and PPC. PPC remains the test environment until I can get a better environment for Intel. 

<img width="497" height="372.5" alt="image" src="https://github.com/user-attachments/assets/4c209ac2-658e-47b0-8608-11f1ae553bf0" />

This screenshot demonstrates the New WindowServer and AppKit.framework that is a drop-in replacement on RhapsdoyOS with some new features

1. Windows can be transparent
2. Windows can have titles. 
3. AppKit supports themes, you can see both the MacintoshInterface style which can have a secondary theme MacOSXInterfaceStyle
4. Windows can be attached in a child-parent relationship so NSDrawer and sheets now work. 
5. Drawing is currently being optimized for transparency. 

The default MacintoshInterfaceStyle with no additional specifier is the Platinum/Copland theme. See AppKit for more information of features that are being added.  



# Dependencies

```#include <sys/types.h>
#include <mach/mach_init.h>
#include <mach/message.h>
#include <dirent.h>
#include <math.h>
#include <setjmp.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
```

# Incorporated, Imported, Embedded
- FreeType (code incorporated into the project)

# Currently Working On
- 2026-11-04 Preparing Drop-In-Replacement of the WindowServer. This is a huge step. In-pass, bug fixing. 
- 2026-11-03 Testing All Drawing Commands
- 2026-11-02 Incorporating Window Transparency

# Testing Mode
You will see `#if defined(WindowServerTesting)` throughout the source code to signify areas where we can launch a separate WindowServer process to test connections. `#if defined(WindowServerTesting)` is also used in AppKit to ensure that we connect to the new WindowServerNew instead of WindowServer process. 

In the testing mode, drawing is sent to a region of `private memory`, instead of accessing `framebuffer` and `driver state`, and will not display on screen. Testing functions are added to extract the produced image for verification. 

# Required Goal
- No ABI/Interface breaking changes. Any upgrades to the server need to make sure older apps can still send draw commands that work. 

## Upgrades In Progress
1. Font Hinting (In Progress)

On Rhapsody/NeXTStep, fonts often have bitmaps for smaller sizes available because supplied fonts do not hint well at lower sizes. We are currently keeping those optimizations in place. 

3. Antialiased Drawing & Text (In Progress)
3. The ability to have windows move in tandem with other windows (i.e the new NSDrawers and attached Modals in AppKit.framework)
4. Transparent Text Drawing

## Completed
1. Transparent Window Compositing (DONE)

## Future Goals
1. Compatibility with both Mac OS X 10.4 while maintaining Rhapsody OS, RhapsodiOS and OpenNext
    - PDF Style Commands (for compatibility with Mac OS X 10+), PPC, Intel, ARM
2. Updated DisplayPostscript emulation. 


History

<img width="399" height="301" alt="image" src="https://github.com/user-attachments/assets/b2df42f4-ab74-4332-94e7-1c9ae9ddf988" />

This screenshot is a test app WindowServerTester that runs a modified WindowServer that runs in RAM. This tool is being used to test future features (like transparent windows). The fake windows you see rendered in the window demonstrate transparent compositing of windows. The next step is to build a version of AppKit and our AppKitTester that send all drawing to WindowServerNew and have it appear in that embedded WindowServer view. 

<img width="400" height="299" alt="image" src="https://github.com/user-attachments/assets/5955b973-2b4a-40a3-afb1-10cf8e3d4d20" />

<img width="400" height="298.5" alt="image" src="https://github.com/user-attachments/assets/cc097a37-64dd-4f6c-a12d-5c0daec982df" />

<img width="400" height="292" alt="image" src="https://github.com/user-attachments/assets/c1c13f67-b330-4b25-8d8f-7b6717acaeb6" />


This screenshot demonstrates WindowServer(new) running with -DWindowServerTesting environment which allows us to use RAM to do all of our drawing so we can test new features. This runs WindowServer in a simulator. AppKit has been rebuilt with a -DWindowServerTesting so all of its draw commands go to the WindowServer(new). This example has an AppKit app running with the MacOSXInterfaceStyle, NSMacintoshInterfaceStyle is still supported and will remain supported. Windows95 and NextStep are also fully supported. I chose to test with MacOSXInterfaceStyle because it has a lot of transparency/translucency. Anti-aliased fonts are now drawing, we now have transparent text.   


