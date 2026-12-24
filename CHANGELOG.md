[VWO Insights SDK v0.4.0]
Released on CocoaPods
    •    Introduced minor changes to key names.

[VWO Insights SDK v0.4.1]
Updated on CocoaPods
Live Summary:
    •    Added: Support for Custom Event implementation.
    •    Added: Support for SyncVisitorProp Event.
    •    Bug Fix: Reverted small changes to key names.
    •    Bug Fix: Fixed issue with Visitor Language filter not working in post-segmentation.
    •    Bug Fix: Corrected the app analysis call.
    •    Bug Fix: Resolved issue of incorrect battery percentage on real devices.

[VWO Insights SDK v0.4.3]
Updated on CocoaPods
Live Summary:
    •    Bug Fix: Addressed issue where iOS was not recording on Android pre-segmentation conditions.
    •    Bug Fix: Fixed issue with auto-capturing events when the app is in the background.
    •    Bug Fix: Resolved zip-related issues.

[VWO Insights SDK v0.4.4]
Updated on CocoaPods
Live Summary:
    •    Bug Fix: Fixed issue where images were not found on the player.

[VWO Insights SDK v0.4.5]
Updated on CocoaPods
Live Summary:
    •    Bug Fix: Fixed orientation issues on devices running iOS 16 and below.
    •    Enhancement: Reduced image size by 50%.
    •    Performance: Improved API performance.
    •    Performance: Enhanced overall SDK performance.
    •    Refactor: Optimized screenshot logic for better efficiency.

[VWO Insights SDK v0.4.6]
Updated on CocoaPods
Live Summary:
    •    Bug Fix: Auto-hide password field when required.
    •    Added: Integrated VWO debug logging.
    •    Added: Anonymize key feature for enhanced privacy.
    •    Bug Fix: Fixed missing Screen Name issue.
    •    Added: Added SDK version key in Config API.

[VWO Insights SDK v0.4.7]
Updated on CocoaPods
Live Summary:
    •    Improvement: Enhanced auto-capture logic.
    •    Improvement: Improved logic for duplicate image handling.
    •    Improvement: Enhanced DSL functionality.
    •    Feature: Made custom events available behind a feature flag.
    •    Integration: Integrated Crashlytics for better crash tracking.

[VWO Insights SDK v0.4.8]
Updated on CocoaPods
Live Summary:
    •    Added: Introduced the "First Click" feature.

[VWO Insights SDK v0.4.9]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Added: Support for Swift Package Manager (SPM) integration.
    •    Added: Continued support for CocoaPods.
    •    Implemented: Added DeadClick feature.
    •    Bug Fix: Fixed issues with dynamic image type changes.
    •    Bug Fix: Resolved UTI key bug.
    •    Bug Fix: Fixed crash related to custom events.
    •    Removed: Removed ScreenList logic.

[VWO Insights SDK v0.4.10]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Bug Fix: Fixed issue with text and password fields being hidden on iOS 17+.

[VWO Insights SDK v0.4.11]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Added: Heatmap percentage feature for iOS.
    •    Added: Stack trace breakdown by ScreenName and Crash Type for iOS Mobile Insights.
    •    Added: Remote logging support for iOS.
    •    Removed: Removed first-click flag from SDK.

[VWO Insights SDK v0.4.12]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Feature: Supported iOS minimum version 12.0.
    •    Bug Fix: Resolved unknown crash issues.
    •    Bug Fix: General bug fixes.

[VWO Insights SDK v0.4.13]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Feature: SetScreenViewed feature.
    •    Optimized: Refined core logic for event capture in the principal class.
    •    Bug Fix: Fixed issue with anonymous attribute handling.

[VWO Insights SDK v0.5.0]
Updated on CocoaPods and Swift Package Manager
Live Summary:
    •    Feature: Support for SwiftUI.
    •    Feature: Introduced manual screen tagging feature.

[VWO Insights SDK v1.0.0] 
What’s New in This Release:
    •    Feature: Implemented Insights FME Linking.

[VWO Insights SDK v1.0.1] 
What’s New in This Release:
    •    Enhancement and optimization

[VWO Insights SDK v1.0.2] 
What’s New in This Release:
    •    Feature: Provide support of integration of Mixpanel and Moengage.

[VWO Insights SDK v1.0.3] 
What’s New in This Release:
    •    Feature: Manaul hiding of view.
    •    Bug Fix: Fixed issue with screen navigation fluctuation.
             
[VWO Insights SDK v1.0.4] 
What’s New in This Release:
    •    Bug Fix: General bug fixes.
    •    Enhancement and optimization.
    •    Users with Xcode versions below 16 should now be able to build and run the SDK without encountering the swift compiler issue.

[VWO Insights SDK v1.0.5] 
What’s New in This Release:
    •    Performance Improvements: Optimized screen navigation for smoother performance on lower-end devices.
    •    UI Fixes: Fixed keyboard flickering issue observed on lower-end devices.

[VWO Insights SDK v1.0.6] 
What's New in This Release:
    •    Performance Improvements: Optimized Mnaual View Hiding for smoother performance on lower-end devices.
    •    Bug Fix: Handled edge cases for linking FME SDK.

[VWO Insights SDK v2.0.0] 
✨ New Feature: In-App Surveys
   Listen to your users in real time.
   Launch beautiful, native surveys directly in your app and capture feedback when it matters most.
   
[VWO Insights SDK v2.1.0] 
✨ What’s New
    We’ve made in-app surveys more powerful and flexible:
   •  Introduced priority controls to define the sequence in which you want to display the surveys
   •  Trigger surveys based on user actions inside your app
   •  Show multiple surveys in a single user session
   •  Faster performance and improved reliability
   
[VWO Insights SDK v2.1.1] 
✨ What’s New
   •  Bug Fix: Implemented performance optimizations and resolved SwiftJSON dependency-related issues.

[VWO Insights SDK v2.1.3] 
✨ What’s New
   •  Bug Fix: Implemented performance optimizations and minor bug fixes.

[VWO Insights SDK v2.1.4] 
✨ What’s New
   •  Security Improvements, Bug fixes and Performance optimizations.

[VWO Insights SDK v2.2.0] 
✨ What's New \
   We're excited to introduce several enhancements that improve visibility, targeting flexibility, and user-level personalization across Mobile Insights and Mobile Surveys.
   
   *  Mobile Surveys now available in Data360
      *  You can now view Mobile Survey interactions directly within Data360 user profiles, alongside events and their properties.
      *  Additionally, when a survey is opened during a Mobile Insights session, it will also be captured within session recordings—giving you richer context into user behaviour.
      
   *  More powerful targeting with advanced trigger operators
      *  We've expanded support for trigger conditions on custom attributes. You can now use AND, OR, and AND THEN operators, along with in-list and not-in-list.
      *  This enables more precise and flexible audience targeting compared to the earlier OR-only support.
      
   *  User switching during runtime
      *  You can now switch users seamlessly within the app. Each switch creates a new session tied to the updated user:
      *  In Mobile Insights, sessions are recorded separately per user
      *  In Mobile Surveys, personalization flows adapt accordingly
      *  This makes it easier to test scenarios and support multi-user environments.

[VWO Insights SDK v2.2.2] 
✨ What’s New
   •  Security Improvements, Bug fixes and Performance optimizations.
   
   
   
[VWO Insights SDK v2.5.0] 
✨ What’s New
   •  Security Improvements, Bug fixes and Performance optimizations.



[VWO Insights SDK v2.6.0] 
✨ What’s New
   •  Optimized SDK Performance & Security
   •  Improved Quota Management System
   •  Optimized for Battery & Low-Network Conditions
   •  Enhanced Component Visibility Handling
   •  Multi-User Login and session continuity Support
   


[VWO Insights SDK v2.6.1] 
✨ What’s New
   •  Improved the list operators support for Mobile Surveys.


[VWO Insights SDK v2.7.0] 
✨ What’s New
   •  Added support for new pricing plan - MAU (Monthly Active Users)
   •  Performance improvements and bug fixes
   •  Exposed getUUID() function


[VWO Insights SDK v2.7.1] 
✨ What’s New
   •  Security Improvements, Bug fixes and Performance optimizations.


[VWO Insights SDK v2.7.2] 
✨ What’s New
   • Bug fixes and Performance optimizations.


[VWO Insights SDK v2.7.5] 
✨ What’s New
   • Integration with Feature Experimentation SDK to support pre-segmentation based on survey response.

