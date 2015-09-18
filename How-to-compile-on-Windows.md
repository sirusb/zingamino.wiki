# Setting environment variables

In this simple tutorial I suppose that you already have installed [OgreSDK](http://www.ogre3d.org/download/sdk) and the following environment variables are set:

 ```ruby
 setx OGRE_ROOT <PATH_TO_OGRE_SDK>
 setx OGRE_DEPENDENCIES_DIR <PATH_TO_COMPILED_DEPENDENCIES>
 ```

also it is preferable to have the boost library installed, if not you can set the `BOOST_ROOT` environment variable to the `OGRE_ROOT/boost` (it didn't work well in my case).

If boost is installed and compiled into your favourite editor (I used VS2012), you can set the following environment variables:

```ruby
setx BOOST_ROOT <PATH_TO_THE_BOOST_DIRECTORY>
setx boost_LIBRARYDIR  BOOT_ROOT/<PATH_TO_THE_COMPILED LIBRARY> #Generally in stage\lib 
setx boost_INCLUDEDIR  BOOT_ROOT
```

# Compile using CMake 
You can then use CMake (in windows you can use CMake-GUI) to compile the code.for example if the code is located in `D:/temp/source`

![File structure](https://bitbucket.org/repo/Xgkey8/images/2344742548-File_structure.png)

You can start CMake and set the source to `D:/temp/Source`  And the build destination to (or any path you want) for example `D:/temp/Source/build`.

![CMake Init](https://bitbucket.org/repo/Xgkey8/images/158200933-CMake_Init.png)

Click config you'll be asked to create the build folder, click ok, then you'll be asked to choose the compiler, if you want to compile for for VS2012 (for example), select Visual Studio 11.

![Select Compiler](https://bitbucket.org/repo/Xgkey8/images/934918246-Select_Compiler.png)

After configuring, you'll be asked to confirm the values of two variables. You can change the value of `CMAKE_INSTALL_PREFIX` if you want (you can just use the default values). then **click configure again**

![Last Config](https://bitbucket.org/repo/Xgkey8/images/2282814773-LastConfig.png)

if everything is ok, click on generate 

![Final CMAKE](https://bitbucket.org/repo/Xgkey8/images/3142779437-FinalCMAKE.png)

Copy the file `dist` in the build directory

In the build directory you'll have VS2012 solution, open it and compile it.

![|Build Solution](https://bitbucket.org/repo/Xgkey8/images/2314840297-Build_Solution.png)

You can find the executable in the `dist/bin`

Hope it helps :)