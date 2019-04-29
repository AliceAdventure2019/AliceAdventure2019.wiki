# **Welcome to the Another Alice Adventure wiki!**

Another Alice Adventure is a 2D game engine designed specifically for creating drag-and-click adventure games. Our target audiences are teenagers who want to create their own games but have no idea where to start. This app can lead you through gameplay "programming" process step by step in a very easy way, and you can learn basic game design principles and computer science concepts.


# Developer Manual
For information about the technical details about the app, please checkout Developer Manual. This software includes three parts: _Editor_, _Compiler_ and _Engine_. The _Editor_ focus on the front-end (UI, data models ....), The _Compiler_ takes care of debugging, parse the saved JSON project file and compile to a readable and runnable JS. The _Engine_ is based on PixiJS, but we wrap it up to make more subroutines. The compiled game.js file relies on the engine API.