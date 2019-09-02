The mobile application development framework [Apache Cordova](https://cordova.apache.org) (formerly PhoneGap) was initially released 2009. The age might indicate that Cordova is mature and stable but maybe too old to keep up with younger cross-platform frameworks. It supports multiple platforms with focus on mobile operating systems. Cordova comes with first-class support for iOS and Android. This can also be seen by the wide range of Cordova Plugins available for these two platforms.

Another story is the Windows support which is the topic of this page. The official Cordova documentation about the Windows platform is outdated and does not provide too much details.  

#### Cordova Windows 10 support
Cordova creates a WWA (Windows Web Application) which is based on HTML and JavaScript with support by the WinJS library. This was one of the supported technology stacks for creating a UWP (Universal Windows Platform) App. Now, it is deprecated and not supported anymore by Visual Studio 2019. Furthermore, Microsoft removed the Apache Cordova tooling support as well from Visual Studio 2019. Microsoft recommends the usage of Visual Studio Code with the [VS Code Cordova tools](https://github.com/Microsoft/vscode-cordova). At the moment this plugin does not support developing Apps for the Windows platform. Only iOS and Android are supported.

This GitHub issue discusses the impact of Microsoft’s decision to deprecate the WWA Platform:
> [Cordova Windows Issue: VS2019 drops .jsproj (UWP JS) support, VS2017 keeps working](https://github.com/apache/cordova-windows/issues/327)

An alternative solution might be the _Cordova Electron_ support which was introduced in February 2019: [Cordova Electron 1.0.0 Released!](https://cordova.apache.org/announcements/2019/02/28/cordova-electron-release-1.0.0.html) Until now the documentation is quite rudimentary about this approach. Plugins are not yet available, and the documentation lacks a description about how such Plugins could be created.
> [Cordova Electron Issue: Documentation](https://github.com/apache/cordova-electron/issues/2)

#### Conclusion
Today, Apache Cordova lacks a stable and future-proof Windows support. Maybe the Cordova Electron support might be an interesting option in future when Plugin developers start supporting this platform approach as well. But now, one of the alternative cross-platform frameworks [Xamarin Forms](https://github.com/xamarin/Xamarin.Forms) or [React Native](https://facebook.github.io/react-native) is the better option when Windows support is required.
