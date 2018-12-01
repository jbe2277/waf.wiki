This article compares the Universal Windows Platform (UWP) with the Windows Presentation Foundation (WPF). 

WPF is an UI technology stack based on the .NET Framework. UWP is a complete new application platform which was introduced as an alternative to the classic Win32 application platform. This evaluation compares both technologies on the application platform level.

UWP provides different UI technology stacks for writing UWP Apps. These are:
* XAML UI and a C# or VB managed backend
* XAML UI and a C++ native backend
* DirectX UI and a C++ native backend
* JavaScript and HTML

This comparison takes for UWP only the _XAML UI and a C# or VB managed backend_ variant into account.

> The term _Universal_ in Universal Windows Platform might be misleading. Apps written for UWP are running only on Microsoft Windows. They cannot be used on other operating systems like Android or iOS. In Microsoft’s context _universal_ means that these Apps are not limited to classic desktop PCs or notebooks. Other device types like Phones or the Xbox are supported as well.

The following comparison table shows how these technologies differentiate from each other:

Topic | WPF | UWP (XAML UI)
--- | --- | ---
Introduced in | 2006 (.NET Framework 3.0) | 2015 (Windows 10)
System Requirements | >= Windows XP | >= Windows 10
Supported device types | PC, Notebook, Tablet | PC, Notebook, Tablet, Phone, Xbox, IoT, Surface Hub
User interaction | Optimized for keyboard and mouse | Optimized for touch
Application model | <ul><li>Classic Windows (Win32) application platform</li><li>Runtime: .NET Framework</li><li>Supported languages: C#, VB or F#</li></ul> | <ul><li>New app platform designed to run on various device types</li><li>Runtime: Windows Runtime (WinRT)</li><li>Supported languages: C# or VB</li></ul>
UI technology stack | WPF is built from scratch with more than 80% managed code. | XAML UI is a complete new native UI stack.
Rendering | Vector graphic UI based on DirectX | Vector graphic UI based on DirectX
Customization | <ul><li>Very flexible and powerful to adapt and restyle UI controls.</li><li>Adaption of control behavior can be done with .NET API.</li></ul> | <ul><li>Like WPF but no that powerful.</li><li>Adaption of control behavior can be done with WinRT API.</li></ul>
Styling / Theming | Styling support is very powerful. But it is also complex. | Similar as WPF but it has much more limitations.
UI Definition | Declarative: XAML (XML dialect) | Declarative: XAML (XML dialect)
Deployment | <ul><li>XCopy deployment</li><li>ClickOnce deployment</li><li>Classic installers (MSI, …)</li></ul> | <p>Limited to Microsoft Store</p><ul><li>Must pass Microsoft’s certification process</li><li>Limitations of pricing</li><li>Microsoft takes 30% of income</li></ul><p>Sideloading for internal distribution</p>
Distribution | No limitations. Does not depend on an App Store. | Only Microsoft Store or Sideloading can be used.
Resource access | Applications can access all resources the user has permission for (e.g. file system). | <p>Resource access is defined by App Capabilities. This way a user sees what the App is allowed to do (e.g. use location service).</p><p>An App cannot overcome some restrictions. Examples:</p><ul><li>FileSystem access is restricted to libraries (e.g. Document library)</li><li>Starting of processes / services is forbidden.</li><li>Interprocess communication is forbidden.</li></ul>
Performance | Managed code is in general slower than native code and requires more memory. | UWP Apps written in C# or VB are compiled to .NET Native. This way the app has almost the high-performance of a native app.
Long term support | Yes. WPF is part of the .NET Framework. | Yes. UWP is part of Windows.
Mature | Yes. This technology is in maintenance mode. Innovative improvements are not expected anymore. | Not yet. This technology is developed actively.
Tool support | Visual Studio XAML designer; Expression Blend | Visual Studio XAML designer; Expression Blend
Known drawbacks | <ul><li>The learning curve is quite steep.</li><li>WPF Apps are slower than UWP Apps because of the managed code.</li></ul> | <ul><li>Distribution and resource access are very limiting.</li></ul>

Here are some characteristics shared by both technologies:
* Support for _Separation of Concerns_:
  * Separate language to describe the UI layout (XAML)
  * Powerful databinding allows a cleaner separation of UI and domain logic
  * Command pattern
  * See also [[Model-View-ViewModel Pattern]]


#### Further readings
1. [[Using Windows Runtime in a .NET desktop application]]