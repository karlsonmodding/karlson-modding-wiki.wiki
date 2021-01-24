# Prerequisites
Before starting to make Karlson mods you need some prerequisites. Let's take a look at them right now.
- First you want to have a basic [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) knowledge
- Second you want to have Visual Studio 2019 (or 2017) installed on your computer ([How to properly setup your IDE](https://github.com/karlsonmodding/karlson-modding-wiki/wiki/Getting-started-with-making-your-own-Karlson-mods#how-to-properly-setup-your-ide))
- Finally you need to be creative!

## How to properly setup your IDE
### Installing Visual Studio
To install Visual Studio, go on [this link](https://visualstudio.microsoft.com/) then choose `Visual Studio` and download the `Community 2019`.
After it's downloaded, open the setup and wait for it to be complete.

### Installing the needed components
Now it will ask you what components to download, you will see a lot of things, what you want is to click on `.NET Desktop Development` and `Universal Windows Platform Development`, now click `Install` and wait until it's finished.

## Making the mod project 
### How to properly setup the project 
To make you Karlson mod project, you want to open Visual Studio and click `Create a new project` then you want to choose `Class Library (.NET Framework) C#`. Now it will ask you for a name, the name will be your dll file name, put whatever you want here.

### Choosing the right .NET version
You will see that it also let you change the .NET Framework version, what you want to chose is `.NET Framework 4.7.2` higher versions will not work. Stick with 4.7.2.

### Referencing the files you need
Now that you created your project, you will see it oppened the main file called `Class1.cs`, you can change that name if you want, for the sake of the tutorial I will call it `Class1`.

Now you should see something called `References` on the right panel, click that to expand it, now you need to right click it and `Add references`. Now a new window appears, you want to choose `Browse`, now you want to go in your Karlson folder, where the EXE of the game is.

If you correctly installed MelonLoader you should see a `MelonLoader` folder. Go in that folder and double click on `MelonLoader.ModHandler.dll`.
Now click browse again and go to your karlson folder, but this time go in `Karlson_Data/Managed` now grab `Assembly-CSharp.dll` and all the `Unity` and `UnityEngine` files. ALL OF THEM.

Now click ok and wait until it imports them in the project.

## Coding ! 
### The Karlson modding documentation
The Karlson modding documentation is a wiki where you can see every fields and method the game offers you. For now the documentation is being worked on. A link will be there soon!

### Actually starting
The moment you all have been waiting for... CODING!
But before that let's setup the basics of MelonLoader. In your `Class1.cs` you need to add these 2 lines

```cs
using MelonLoader;
// ...
[assembly: MelonInfo(typeof(MyKarlsonMod.Class1), "My Mod Name", "version", "Author Name")] // Here MyKarlsonMod is the name of your namespace, and Class1 is the name of the melonmod class
[assembly: MelonGame("Dani", "Karlson")] // Please note that Dani and Karlson here are important, it tells MelonLoader that our mod is made for Karlson.
```

Now you want your `Class1` to inherits MelonMod, like so.
```cs
//...
using MelonLoader;
[assembly: MelonInfo(typeof(MyKarlsonMod.Class1), "My Mod Name", "version", "Author Name")]
[assembly: MelonGame("Dani", "Karlson")]
//...
namespace MyKarlsonMod
{
    public class Class1 : MelonMod
    {

    }
}
```

Now that your MelonMod is setup correclty, we can finally make a mod.

### Making a simple mod
- WIP