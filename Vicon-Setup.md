## Vicon SDK

### OS X 10.9 
Command for compiling Vicon's SDK on OS X Mavericks. Don't forget the library include!

`g++ ViconDataStreamSDK_CPPTest.cpp -mmacosx-version-min=10.4 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk -arch i386 -arch x86_64 -O2 -lViconDataStreamSDK_CPP -L .
`

### Linux
Grab the [Datastream SDK](https://github.com/ethz-asl/ros-drivers/tree/master/vicon_bridge/vicon_sdk).

    cp libViconDataStreamSDK_CPP.so /usr/lib/
    g++ ViconDataStreamSDK_CPPTest.cpp -L . -lViconDataStreamSDK_CPP -o vicontest.ex
