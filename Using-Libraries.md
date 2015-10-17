Welcome to the Swift2_Playgrounds wiki!

Libraries ... the most important tool of a programmer

*Need to find Swift versions:*

http://www.raywenderlich.com/21987/top-10-most-useful-ios-libraries-to-know-and-love

https://medium.com/ios-os-x-development/things-i-wish-i-had-known-before-starting-ios-development-part-2-d696eec65866

Check this often:
http://ios.devtools.me/

Three (3) methods.

## 1) CocoaPods
CocoaPods is the dependency manager for Swift and Objective-C Cocoa projects. It has almost ten thousand libraries and can help you scale your projects elegantly. It is the most effective way to manage dependencies similar to Ruby Gems in approach.
There is a hilarious youtube video by Google Developers explaining why you must use CocoaPods in your projects.

Oldest and most used ... so not covered ... LOL

## 2) Git Submodules (Native)
You can also use git submodules to organize your dependencies as sub repos in your project. The advantage submodules have over Cocoapods is that submodules are sub-repos — not only does this mean that git and git GUIs implicitly recognize them and more and more support easily working with them, it also means that your dependencies stay connected the wonderful world their git repos, Cocoapods or not, reside in.
The problem with git submodules is this: your project doesn’t have the source for code you depend on. It only has a reference to the submodule’s repository. And most of the time you don’t even control that repository.

Does not track dependency of dependencies.

## 3) Carthage

https://realm.io/news/swift-dependency-management-with-carthage/

Carthage is intended to be the simplest way to add frameworks to your Cocoa application.

The basic workflow looks something like this:

* Create a Cartfile that lists the frameworks you’d like to use in your project.
* Run Carthage, which fetches and builds each framework you’ve listed.
* Drag the built .framework binaries into your application’s Xcode project.
* Carthage builds your dependencies and provides you with binary frameworks, but you retain full control over your project structure and setup. Carthage does not automatically modify your project files or your build settings.


**Difference to CocoaPods**

Ultimately, we created Carthage because we wanted the simplest tool possible—a dependency manager that gets the job done without taking over the responsibility of Xcode, and without creating extra work for framework authors. CocoaPods offers many amazing features that Carthage will never have, at the expense of additional complexity.

http://siki.io/using-carthage/
***
Example of using all three methods with the same library  :+1: 

https://github.com/Alamofire/Alamofire
___
Nike
Portland, OR
christian.noon@gmail.com
Joined on Dec 17, 2009