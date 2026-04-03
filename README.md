# Quoridor (Mobile 3.1)

This is the Android port of my Quoridor application, with support for cross-platform online play
## Instructions for Build and Use

[Program Demo](https://youtu.be/HwVgqUxwNkE)
[Code Walkthrough](https://youtu.be/xQ4g_3tHRTg)

Steps to build and/or run the software:

1. The software is already built and ready!
2. Download the file 'Quoridor-Mobile.apk' to your Android device to install the app, then run it like any other app
3. Alternatively, open the project in Android Studio, and use its built-in VM tools to run from your computer - but then why not use the desktop version?

If you want to connect to your own server, not the one I have hosted at https://portfolio-quoridor-server.onrender.com, you will need to set "baseUrl" in the ServerProxy class to the location of your new server, then re-build the .apk file.

Instructions for using the software:

1. All menus and options are controlled by tapping the UI elements
2. For rules of play of Quoridor, see the Rules page in the application
3. For help with the gameplay controls, see the Help page available in local games
4. 

## Development Environment

To recreate the development environment, you need the following software and/or libraries with the specified versions:

* Android Studio
* Kotlin
* LibGDX with Scene2D
* Ktor

## Useful Websites to Learn More

I found these websites useful in developing this software:

* [LibGDX Wiki](https://libgdx.com/wiki)
* [From the Ground Up: Scene2D.UI Tutorials](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials)
* [LibGDX Subreddit](https://www.reddit.com/r/libgdx/)
* [Ktor Documentation](https://ktor.io/docs)
* [Android Developer Tools](https://developer.android.com)


## Future Work

The following items I plan to fix, improve, and/or add to this project in the future:

* [ ] Allow players to choose their own color, and name locally
* [ ] Make my own graphical skin, rather than use a pre-baked one
* [ ] Add images to the rules to illustrate
