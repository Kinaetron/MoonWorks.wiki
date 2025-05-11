# Setting Up Moonworks

## Windows Setup
You'll want to setup a IDE to start working with Moonworks. You can go with either Visual Studio Code or Visual Studio 2022. I would suggest going with Visual Studio Code, it's light and cross platform. This document is going to assumes you're using Visual Studio Code.

### Visual Studio Code
* Download it from [here](https://code.visualstudio.com/download).
* Download the .NET 9 SDK from [here](https://dotnet.microsoft.com/en-us/download/dotnet).

Now open up VSCode, hit Ctrl+Shift+X to go to the extensions view, then search for "C# Dev Kit". Install the kit from the marketplace and let it download. Once that's done you're ready to go.

## Git 
I would highly suggest you use Git instead of downloading the code directly. Git allows you to cleanly update your version of Moonworks and generally makes code management easier. You can either use Git via a command line or you can download Github Desktop a Git GUI Application.

* Download Git [here](https://git-scm.com/downloads)
* Download Github Desktop [here](https://desktop.github.com/download/)


## Download Moonworks
Select somewhere you want to download Moonworks to, I would suggest somewhere that will be easy for your game projects to access it from. Once you selected somewhere either

- Use this command for Git ```git clone --recursive https://github.com/MoonsideGames/MoonWorks```
- For Github Desktop, go to file -> Clone repository copy in ```https://github.com/MoonsideGames/MoonWorks.git```

So maybe you're wondering why Moonworks uses ```git clone --recursive``` instead of just ```git clone```. The reason is that Moonworks relies on a number of code libraries to work such as SDL3 and IRO, in order to make sure their sources are downloaded too you need use the use the recursive command. Github Desktop does this for you automatically so it isn't needed there.

## Download Native Libraries
Moonworks uses several native libraries for various pieces of functionality, such as window management, input, and audio output.

Here's what we use and why:

* [SDL3](https://github.com/flibitijibibo/SDL3-CS) - Window management, Input, Graphics
* [IRO](https://github.com/MoonsideGames/IRO) - Image Loading
* [FAudio](https://github.com/FNA-XNA/FAudio) - Audio
* [Wellspring](https://github.com/MoonsideGames/Wellspring) - Font Rendering
* [dav1dfile](https://github.com/MoonsideGames/dav1dfile) - Compressed Video

You can find the libraries precompiled [here](https://moonside.games/files/moonlibs.tar.gz). This contains all of the native libraries for Windows, Linux and Mac.

Extract them to a **moonlibs** folder for later use.

## Create A Project

`
* Start off with creating a new console application with either command prompt or powershell with this command.
 ```dotnet new console -n YourProjectName```
 * Then go into the project with this command
```cd  YourProjectName```
 * If you're using only Visual Studio Code, you'll need to create a Solution file too.
```dotnet new sln -n YourProjectName```
 * and add your project to the solution.
```dotnet sln add YourProjectName.csproj```
* Run this command which will add the Moonworks library to your Solution ```dotnet sln add *Rest of Path*/Moonworks/MoonWorks.csproj```
* Run this command to reference Moonworks project in your Project ```dotnet add YourProjectName.csproj reference *Rest of Path*/Moonworks/MoonWorks.csproj```

You'll also need to copy the native libraries you downloaded in the earlier step each time you build the project. You can do this opening up a text editor and copy the xml below. Take note that at each section where I wrote Rest of Path, you need to point it to the folder (**moonlibs**) where those native binaries are. Now save this file as CopyMoonlibs.targets in the same folder where the project is at the top level you should see a csproj / sln file in there.
```
<?xml version="1.0" encoding="utf-8"?>
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">

	<Target Name="Runtime ID"  AfterTargets="Build">
    	<Message Text="Runtime ID: $(RuntimeIdentifier)" Importance="high"/>
	</Target>

	<ItemGroup Condition="$([System.Runtime.InteropServices.RuntimeInformation]::IsOSPlatform($([System.Runtime.InteropServices.OSPlatform]::Windows)))">
		<Content Include="*Rest of Path*\moonlibs\win64\*.*">
			<Link>%(RecursiveDir)%(Filename)%(Extension)</Link>
			<CopyToOutputDirectory>Always</CopyToOutputDirectory>
		</Content>
	</ItemGroup>
	<ItemGroup Condition="$([System.Runtime.InteropServices.RuntimeInformation]::IsOSPlatform($([System.Runtime.InteropServices.OSPlatform]::Linux)))">
		<Content Include="*Rest of Path*\moonlibs\lib64\*.*">
			<Link>%(RecursiveDir)%(Filename)%(Extension)</Link>
			<CopyToOutputDirectory>Always</CopyToOutputDirectory>
		</Content>
	</ItemGroup>
	<ItemGroup Condition="$([System.Runtime.InteropServices.RuntimeInformation]::IsOSPlatform($([System.Runtime.InteropServices.OSPlatform]::OSX)))">
		<Content Include="*Rest of Path*\moonlibs\macos\*.*">
			<Link>%(RecursiveDir)%(Filename)%(Extension)</Link>
			<CopyToOutputDirectory>Always</CopyToOutputDirectory>
		</Content>
	</ItemGroup>
</Project>
```

* Then open your project with this command ```code .```
* Then open up your .csproj file and add ```<Import Project=".\CopyMoonlibs.targets" />``` just before ```</PropertyGroup>```
So now you should have a VSCode project open with a file called Program.cs. First make sure your project builds correctly. 
* Press the Run and Debug button and that should just build and run

Create a new file in your project called ExampleGame and copy this section of code into it.

```
using MoonWorks;
using MoonWorks.Graphics;

namespace *Your project name*;

public class ExampleGame : Game
{
    public ExampleGame(
        AppInfo appInfo,
        WindowCreateInfo windowCreateInfo,
        FramePacingSettings framePacingSettings
        ) : base(
            appInfo,
            windowCreateInfo,
            framePacingSettings,
            ShaderFormat.SPIRV | ShaderFormat.DXIL | ShaderFormat.MSL | ShaderFormat.DXBC)
    {
    }

    protected override void Update(TimeSpan delta) { }

    protected override void Draw(double alpha)
    {
        CommandBuffer cmdbuf = GraphicsDevice.AcquireCommandBuffer();
        Texture swapchainTexture = cmdbuf.AcquireSwapchainTexture(MainWindow);
        if (swapchainTexture != null)
        {
            var renderPass = cmdbuf.BeginRenderPass(
                new ColorTargetInfo(swapchainTexture, Color.CornflowerBlue)
            );
            cmdbuf.EndRenderPass(renderPass);
        }
        GraphicsDevice.Submit(cmdbuf);
    }
}
```

Finally open up your Program.cs and copy in the below code
```
using MoonWorks;

namespace *Your project name*;

internal class Program
{
    static void Main()
    {
        var windowCreateInfo = new WindowCreateInfo(
             "Example Game",
             1280,
             720,
             ScreenMode.Windowed
         );

        var framePacingSettings = FramePacingSettings.CreateLatencyOptimized(60);

        var game = new ExampleGame(
            new AppInfo("Example Game", "ExampleGame"),
            windowCreateInfo,
            framePacingSettings);

        game.Run();
    }
}
```
Press the Run and Debug button again and that should just show up an empty blue screen. Congratulations, you've just built and run your first Moonworks game project !