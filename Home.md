# **Welcome to the Another Alice Adventure wiki!**

Another Alice Adventure is a 2D game engine designed specifically for creating point-and-click adventure games. Our target audiences are middle schoolers who want to create their first adventure games but have no idea where to start. This app can lead you through a puzzle design process step by step in a very easy way, and you can learn basic game design principles like state changes, verbs and backward thinking throughout the process.

# Developer Manual

For information about the technical details about the app, please check out Developer Manual. This software includes three parts: _Editor_, _Compiler_ and _Engine_. The _Editor_ focus on the front-end (UI, data models ....). It produces a `.aap` file as the project file in JSON format. The _Compiler_ takes care of the project file. It parses the saved JSON project file and compiles it to a readable and runnable JavaScript file. The _Engine_ is based on PixiJS, but we wrap it up based on our puzzle building process to make it more modular and extendable. The `game.js` file produced by the compiler relies on the engine API.

![Overview](images/Overview.png)
