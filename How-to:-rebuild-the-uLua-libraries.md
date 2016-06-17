uLua² 已预编译好了各平台所需要的库文件，并默认集成了 protoc-gen-lua。  
uLua² already includes libraries for all the supported platforms, with protoc-gen-lua integrated.
* Android  
Plugins/Android/libulua.so，based on LuaJIT-2.0.4
* iOS  
Plugins/iOS/libulua.a，based on LuaJIT-2.1.0-beta2
* Editor on Windows x86  
Plugins/x86/ulua.dll, based on LuaJIT-2.0.4
* Editor on Windows x86_64  
Plugins/x86_64/ulua.dll, based on LuaJIT-2.0.4
* Editor on Mac OSX  
Plugins/ulua.bundle， based on lua-5.1.5

如果你需要修改底层 Lua 库，比如升级 Lua/LuaJIT 版本或者集成其他代码文件，则需要按照以下步骤操作并重新编译各平台的库文件：  
You need to do the following steps to rebuild libraries for all the platforms if you want to modify the library, for example upgrade Lua/LuaJIT version or integrate other .c files:
* 进入 Tools/uLua/Source 目录  
Change directory to Tools/uLua/Source
* 修改对应的 build-xxx.sh  
Modify the corresponding build-xxx.sh script
 * 指定需要使用的 Lua 路径  
Specify the Lua path
 * 添加额外代码文件到编译列表中  
Add extra .c files to the commands
* 执行该脚本以生成对应的库文件  
Execute the script to generate library for the platform
 * 新生成的库文件存放于 Tools/uLua/Source/Plugins/ 下对应平台文件夹内  
The generated library is in the platform directory under Tools/uLua/Source/Plugins/
* 最后，从拷贝新生成的库文件（Tools/uLua/Source/Plugins/*）到 Unity 工程下的 Plugins 目录下（Assets/uLua/Plugins/*）  
Make sure to copy the generated libraries (Tools/uLua/Source/Plugins/*) to Unity project (Assets/uLua/Plugins/*)

## Android
1. 在系统中安装 NDK  
Install the NDK
2. 在文本编辑器中打开对应 .sh 脚本  
Open the .sh script in text editor
 1. 修改 LUAJIT_VER、NDK、NDKVER、NDKP 这几个变量以符合你的系统环境  
Modify LUAJIT_VER, NDK, NDKVER, NDKP to match your environment
 2. 仿照 pb.c 的方式添加需要加入编译的命令  
Add your .c to the commands as pb.c does
3. 在终端中执行该脚本  
Execute the script in terminal (Mac OSX Terminal or Windows MinGW/Cygwin)
```
./build-android_with_pb.sh
```

## iOS  
1. 在文本编辑器中打开对应 .sh 脚本  
Open the .sh script in text editor
 1. 修改 LUAJIT_VER 变量以符合你的系统环境  
Modify LUAJIT_VER to match your environment
 2. 仿照 pb.c 的方式添加需要加入编译的命令  
Add your .c to the commands as pb.c does
2. 在终端中执行该脚本  
Execute the script in terminal (Mac OSX Terminal only)
```
./build-ios_with_pb.sh
```

## Unity Editor on Windows x86  
1. 在文本编辑器中打开对应 .sh 脚本  
Open the .sh script in text editor
 1. 修改 LUAJIT_VER 变量以符合你的系统环境  
Modify LUAJIT_VER to match your environment
 2. 仿照 pb.c 的方式添加需要加入编译的命令  
Add your .c to the commands as pb.c does
2. 在终端中执行该脚本  
Execute the script in terminal (Windows MinGW/Cygwin only)
```
./build-windows-x86_with_pb.sh
```

## Unity Editor on Windows x86_64  
1. 在文本编辑器中打开对应 .sh 脚本  
Open the .sh script in text editor
 1. 修改 LUAJIT_VER 变量以符合你的系统环境  
Modify LUAJIT_VER to match your environment
 2. 仿照 pb.c 的方式添加需要加入编译的命令  
Add your .c to the commands as pb.c does
2. 在终端中执行（Windows MinGW/Cygwin）该脚本  
Execute the script in terminal (Windows MinGW/Cygwin only)
```
./build-windows-x86_64_with_pb.sh
```

## Unity Editor on Mac OSX  
1. 在文本编辑器中打开对应 .sh 脚本  
Open the .sh script in text editor
 1. 修改 LUAJIT_VER 变量以符合你的系统环境  
Modify LUAJIT_VER to match your environment
 2. 仿照 pb.c 的方式添加需要加入编译的命令  
Add your .c to the commands as pb.c does
2. 在终端中执行该脚本  
Execute the script in terminal (Mac OSX Terminal only)
```
./build-osx_with_pb.sh
```