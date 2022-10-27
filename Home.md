Fixes and support 

Thread originally from here: https://github.com/scanlime/fadecandy/issues/132

[orgicus](https://github.com/orgicus) commented [on Mar 30, 2021](https://github.com/scanlime/fadecandy/issues/132#issuecomment-810531825) • 
If it helps, I've also uploaded a binary [here](https://sensori.al/fadecandy/fcserver-osx).
-- self hosted by jordan shaw: https://www.dropbox.com/s/w4io3zb5t2q60pf/fcserver-osx?dl=0
Note that once downloaded you may need to change permissions to make it executable for your user.
To do so :

Open Terminal
Type chmod +x (space after chmod, space after +x)
Drag and drop the downloaded fcserver-osx file and Hit Enter.
"Should" (famous last words) be able to run it after doing this (if it didn't work the first time).

To compile from source you will need a c++ compiler and make installed as a minimum.
Generally, if you have XCode Build Tools you should be good to go using Terminal:

clone the repo along with dependencies (recursively): git clone https://github.com/scanlime/fadecandy --recursive (this will pull libusbx, libwebsockets and rapidjson)
navigate to the server folder: cd fadecandy/server (enter repo and server folder within it)
build submodules (dependencies): make submodules
build fadecandy server: make (this should output the fcserver executable in the server folder: feel free to move it as required)
The steps are pretty much from [server readme](https://github.com/scanlime/fadecandy/tree/master/server#getting-started)

An alternative for more advanced users is CMake.:

install CMake (if it isn't already installed): (this can be easily via [Homebrew](https://brew.sh/) or [CMake-GUI](https://cmake.org/download/) (as long the cmake command has been added to the PATH environment variable during install)
download the repo recursively and navigate to the server as listed above: git clone https://github.com/scanlime/fadecandy --recursive && cd fadecandy
make a build folder and enter it: mkdir build && cd build
run cmake to generate Makefiles: cmake .. (this will use the CMakeLists.txt file from the server folder above (hence ..))
run make to build: this will output fcserver in the current build folder
The same thing can be done using CMake-GUI :

press Browse Source... and select the path fadecandy/server folder
press Browse Build... and select the path to fadecandy/server/build (if the build folder doesn't exist, but the rest of the path is correct CMake-GUI will ask if you want it to make this folder for you)
press Configure: If you have XCode installed and want to compile this way feel free to try it (I haven't tried that option though), otherwise with XCode build tools, Unix Makefiles should work
press Generate to generate the xcode project or Makefiles
compile (either using XCode or navigating to the fadecandy/server/build folder in Terminal and running Make)
Hope I didn't miss anything and hope this helps :)

@[ultra-vi0let](https://github.com/ultra-vi0let)
ultra-vi0let commented [on Jul 20, 2021](https://github.com/scanlime/fadecandy/issues/132#issuecomment-883605556)
@orgicus @dplakon @sohanmurthy @platinumjesus one thousand thanks to all of you.

so often its the dumb little things you overlook. I tried every which way to get this to work only to find out that in the end I was still trying to run the old build of the server because the newly built one was actually ending up inside of fadecandy/server/ instead of fadecandy/bin/, which of course was mentioned but I totally missed it. Sheesh lol.

Downloading the precompiled executable from the links in this thread didn't work for me. So it's likely you'll need the build tools that @orgicus mentioned so you can compile it yourself.

I suspect that some may have failed to change the makefile before attempting this. Many in this community aren't super fluent in the technical side (like myself) so I'll be slightly verbose here.

To anyone who has made it this far and still having trouble, this is what worked for me using make.

Open a terminal shell and get a fresh clone of the repo along with dependencies (recursively): git clone https://github.com/scanlime/fadecandy --recursive It will download to your home folder.
Use whatever method you want to navigate to ~/fadecandy/server and edit the file MakeFile as detailed in https://github.com/scanlime/fadecandy/issues/132#issuecomment-564298422 above : change -m32 to -m64 in lines 45 and 46. Save the file.
If it's not already, point your terminal shell at the server folder: cd fadecandy/server
Now make the submodules with your updated MakeFile: make submodules
Finally, you can now build your new fcserver: make
The new executable will end up in the same folder you're running the command from, so you may want to move it to fadecandy/bin where the other executables are and rename it as fcserver64 or something similar.
You should now be able to run a fadecandy server on a Mac running Catalina by executing that file.
Another trivial tip I'll include is to just make sure you're working with the right folders and files if you are disorganized like I am and have multiple instances of the fadecandy repo living on your computer.

Once again thank you very much to everyone in this thread. I really needed to get this going again!