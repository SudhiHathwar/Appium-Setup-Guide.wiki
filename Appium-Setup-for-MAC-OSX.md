![](file:///Users/ramanan/Desktop/abc.png)Welcome to the Appium-Setup-Guide wiki!

# Xcode

Download and install Xcode (latest version) from Apple App Store. You don’t need any apple developer account to do that.

# Install Homebrew

Open a terminal and run below command
Command: /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install JAVA

Download and install JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
Set JAVA_HOME in bash profile.

# Install Node

Download and install node from [here](https://nodejs.org/en/download/)
Or install from brew using the following command: brew install node

# Install Android Studio

Download and install Android studio from [here](https://developer.android.com/studio/#mac-bundle)

# Install Carthage 

If running tests on IOS devices, then install carthage via brew using following command brew install carthage

# Install Appium

Install Appium Desktop from [here] (http://appium.io/)
Or from terminal using the following command: npm install -g appium

To verify whether the appium setup run the following commands

1. npm install -g appium-doctor
2. appium-doctor --android

And make sure all the checks are green. If anything is missing, please install via brew.





