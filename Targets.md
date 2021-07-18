## Intro

go2hx compiles Go code into Haxe code and as such uses the Haxe compiler to generate Haxe target code. All targets except php/java(jvm will be supported) is planned to be supported.

## Automatic

go2hx ships with a build config generator to make it easy to turn Go code into the target of your choosing. 

It works by adding the name of the target as a flag for example:
```
lix go2hx ./main.go -cpp bin
```

This will compile ``main.go`` into the ``golibs`` folder as normal but will also run a Haxe command for the compiler targetting c++ exporting out to ``bin`` folder.
If you want to save the build command into a config you can add ``-saveconfig build.hxml`` to run the build config it's as easy as 
```
haxe build.hxml
```

## Manual

Creates the lix scope in order to set a Haxe version.
```
lix scope create
```
Set the Haxe version to 4.2.0 or later.
```
lix use haxe 4.2.0
```
Install go2hx again but this time as a library.
```
lix install https://github.com/go2hx/go2hx
```
Install hxcpp the Haxe compiler for C++

```
lix install https://github.com/HaxeFoundation/hxcpp
```

Compile the main.go file from Go to Haxe code.
```
lix run go2hx ./main.go
```

The best way is to create a build.hxml, and then these commands arguments should be sufficent to build the Haxe code into C++ that will be located in the ``build`` folder (``./`` doesn't work)

**build.hxml**

```hxml
-main command_line_arguments.Main
-cp golibs
-lib go2hx
-lib hxcpp
-cpp build
```

Then run:
```
haxe build.hxml
```

