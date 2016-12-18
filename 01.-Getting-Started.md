## NPM

To get started, no need to download this repository. Instead you will use our NPM module `chui`. To install it, open your terminal and run:

```npm i -g chui```

If you are on macOS or Linux, you may need to run NPM with the `sudo` command since this gets install in your systems internal directories.

Once this is install, you can begin using it. Probably the first thing you want to do is get all the examples so you can see what ChocolateChip-UI has to offer. Just run:

```chui -e```

This will put a folder call `Chui Examples` on your desktop. Inside you will find lots of examples of layouts, them customization and widgets. These are all double clickable to launch in your browser. All the examples use the iOS theme by default. But you can change the to the Android theme by opening them in a text editor and changing the stylesheet link from `chui-ios.min.css` to `chui-android.min.css`.

If you would like to see some sample apps, you can. Just run:

```chui -r```

This will put a folder named `Chui Reference Apps` on your desktop. There are four reference apps: Fragranž, SFCoffee TodoMVC and Vino. Inside you will find two folders: basic and jspm. Basic have four apps written with plain JavaScript, you can open them in your browser by double clicking them. The four apps in jspm require an installation and build step. This is because they are written using ECMAScript 2015 (ES6) and require Babel, JSPM and Browsersync. To run them, do the following:

```npm i```

When this finishes, run:

```jspm i```

When this finishes, run:

`gulp`

This will build the code and launch it in the browser with a node server instance.

## Setting Up Your First Project

Chui provides a number of arguments that let you set up a project quickly to get you going. The simplest project you can make is:

`chui -n MyProjectName`

Whatever comes after `-n` will be your projects name. After running this command you will find a folder with that name on your desktop. Inside will be the themes, JavaScript and index.html that form the core of your app. It includes a basic view rendering some stock data. This uses the iOS theme by default. To make a project for Android, just include the correct flag: 

`chui -n MyProject -o android`

## Other Layout Options

If you know what type of app you intend to make, you can tell `chui` to set up a starter project with some widgets already working. You will of course need to modify them to fit your information architecture. There are four three types of projects you can create:

`chui -n MyProject -t navigation`

`chui -n MyProject -t slideout`

`chui -n MyProject -t tabbar`

You can add the `-o android` flag to the above to get the Android version:

`chui -n MyProject -t navigation -o android`

## Stepping Up To ES6

If you are already comfortable using ES6 and would like to take advantage of ES6 modules for organizing  your project, you can have `chui` set up your project for that. Just use the `-j` flag with your command:

`chui -n MyProject -t navigation -j`

`chui -n MyProject -t slideout -j`

`chui -n MyProject -t tabbar -j`

And of course you can add the `-o android` flag to the above for the Android version.

Once you've create a new project for ES6, open your terminal and cd to the folder. Then run:

`npm i`

When that finishes, run:

`jspm I`

When that finishes, you can run

`gulp`

This will build your project and launch it in the browser. To work on your ES6 projects, open the `dev` folder. Every time you edit and save the files in that folder, `gulp` will build and reload your app in the browser. This is because the initial build command sets up watchers on the `dev` folder. The build all the files in `dev`, compiles them, combines them into one file and minifies them. The resulting file, `app.js` gets put into the `js` folder. This is minified and includes a `.map` file. Your app loads this to run. You only work in the dev folder and the build script outputs the result for you in `js` folder.

###NPM

To learn more about our NPM module `chui`, please visit the [NPM page](https://www.npmjs.com/package/chui).