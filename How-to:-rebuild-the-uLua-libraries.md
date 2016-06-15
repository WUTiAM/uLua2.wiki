uLua² 已预编译好了各平台所需要的库文件，默认集成了 protoc-gen-lua，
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

如果需要升级 Lua 到 5.3 或者集成其他代码文件，则需要重新编译各平台的库文件。

进入 Tools/uLua/Source 目录下，修改对应的 build-xxx.sh，指定需要使用的 Lua 路径，添加额外代码文件到编译列表中，然后执行该 build-xxx.sh 以生成对应的库文件。新生成的库文件存放于 Tools/uLua/Source/Plugins/ 下对应平台文件夹内。

！！最后，别忘了从拷贝新生成的库文件（Tools/uLua/Source/Plugins/*）到 Unity 工程下的 Plugins 目录下（Assets/uLua/Plugins/*）。

## Android
Execute in the Terminal on Mac OSX or MinGW/Cygwin on Windows:
···./build-android_with_pb.sh
···

## iOS  
Plugins/iOS/libulua.a，based on LuaJIT-2.1.0-beta2

## Editor on Windows x86  
Plugins/x86/ulua.dll, based on LuaJIT-2.0.4

## Editor on Windows x86_64  
Plugins/x86_64/ulua.dll, based on LuaJIT-2.0.4

## Editor on Mac OSX  
Plugins/ulua.bundle， based on lua-5.1.5