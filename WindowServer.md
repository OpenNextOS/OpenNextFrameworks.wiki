# WindowServer

Reimplementation (PPC): In Progress (2027-10-31)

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

# Strong Goals
- Compiler settings through defined(DistributionRhapsodyOS) to run under vanilla Mac OS X Server 1.2v3 

## Upgrades In Progress
1. Transparent Window Compositing
2. The ability to have windows move in tandem with other windows (i.e the new NSDrawers and attached Modals in AppKit.framework)
3. Antialiased Drawing & Text
4. Transparent Text Drawing

## Future Goals
1. PDF Style Commands (for compatibility with Mac OS X 10+), PPC, Intel, ARM