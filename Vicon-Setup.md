## Vicon SDK

Command for compiling Vicon's SDK on OS X Mavericks. Don't forget the library include!

`g++ ViconDataStreamSDK_CPPTest.cpp -mmacosx-version-min=10.4 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk -arch i386 -arch x86_64 -O2 -lViconDataStreamSDK_CPP -L .
`