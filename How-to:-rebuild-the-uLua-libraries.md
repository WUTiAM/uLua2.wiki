uLua² 已预编译好了各平台所需要的库文件，并默认集成了 protoc-gen-lua。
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

如果你需要修改底层 Lua 库，比如升级 Lua 到 5.3 或者集成其他代码文件，则需要按照以下步骤操作并重新编译各平台的库文件：
* 进入 Tools/uLua/Source 目录
* 修改对应的 build-xxx.sh
 * 指定需要使用的 Lua 路径
 * 添加额外代码文件到编译列表中
* 执行该脚本以生成对应的库文件
 * 新生成的库文件存放于 Tools/uLua/Source/Plugins/ 下对应平台文件夹内
* 最后，从拷贝新生成的库文件（Tools/uLua/Source/Plugins/*）到 Unity 工程下的 Plugins 目录下（Assets/uLua/Plugins/*）

## Android
1. 在系统中安装 NDK
2. 在文本编辑器中打开 build-android_with_pb.sh
 1. 修改 LUAJIT_VER、NDK、NDKVER、NDKP 这几个变量以符合你的系统环境
 2. 仿照 pb.c 的方式添加需要加入编译的命令
3. 在终端中执行（Mac OSX Terminal or Windows MinGW/Cygwin）该脚本
```
./build-android_with_pb.sh
```

## iOS  
1. 在文本编辑器中打开 build-ios_with_pb.sh
 1. 修改 LUAJIT_VER 变量以符合你的系统环境
 2. 仿照 pb.c 的方式添加需要加入编译的命令
2. 在终端中执行（Mac OSX Terminal）该脚本
```
./build-ios_with_pb.sh
```

## Editor on Windows x86  
1. 在文本编辑器中打开 build-windows-x86_with_pb.sh
 1. 修改 LUAJIT_VER 变量以符合你的系统环境
 2. 仿照 pb.c 的方式添加需要加入编译的命令
2. 在终端中执行（Windows MinGW/Cygwin）该脚本
```
./build-windows-x86_with_pb.sh
```

## Editor on Windows x86_64  
1. 在文本编辑器中打开 build-windows-x86_64_with_pb.sh
 1. 修改 LUAJIT_VER 变量以符合你的系统环境
 2. 仿照 pb.c 的方式添加需要加入编译的命令
2. 在终端中执行（Windows MinGW/Cygwin）该脚本
```
./build-windows-x86_64_with_pb.sh
```

## Editor on Mac OSX  
1. 在文本编辑器中打开 build-osx_with_pb.sh
 1. 修改 LUAJIT_VER 变量以符合你的系统环境
 2. 仿照 pb.c 的方式添加需要加入编译的命令
2. 在终端中执行（Mac OSX Terminal）该脚本
```
./build-osx_with_pb.sh
```