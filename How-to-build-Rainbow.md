In order to build Rainbow you will need **git** installed and included in your PATH environment variable.

## Windows
On Windows you will need a recent version of Visual Studio Community (2015 and 2019 should work just fine).

Move to a directory with write permissions and clone the repository:

`git clone https://github.com/marco-calautti/Rainbow.git`

**You MUST CLONE the repository. Downloading the zip package from github will prevent Rainbow from compiling.**

Open **Rainbow.sln** in Visual Studio.

Select **Release** as the build configuration and press F6.

The compiled files will be found in Rainbow.App\bin\v3.5\Release.

## Linux/OSX: 
On Linux, you can insta MonoDevelop along with all its dependencies with your distribution's package manager.

On OSX, download Xamarin Studio from the [official site](http://www.monodevelop.com/download/) along with the Mono+GTK# package.
You will also need the XCode command line tools. Please refer to [this guide](http://www.hongkiat.com/blog/mountain-lion-git-fix/).

Move to a directory with write permissions and clone the repository:

`git clone https://github.com/marco-calautti/Rainbow.git`

**You MUST CLONE the repository. Downloading the zip package from github will prevent Rainbow from compiling.**

Open **Rainbow.sln** in MonoDevelop/Xamarin Studio.

Select **Release** as the build configuration and press F8.

The compiled files will be found in Rainbow.App/bin/v3.5/Release.