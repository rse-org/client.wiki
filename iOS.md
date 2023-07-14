Tips & tricks for iOS

- How to fix missing device/events while using Firebase live debug view.
  - App must be run from XCode
  - Scheme defines these command line arguments.
    - `-FIRDebugEnabled`
    - `-FIRAnalyticsDebugEnabled`
  - Restart emulator.
  - Issue with "setting" those args within Android Studio:
    - https://github.com/flutter/flutter/issues/17043
    - https://github.com/flutter/flutter/issues/17043
