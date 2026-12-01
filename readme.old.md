## Setup
* Get the `Nightly 0.8.1.68-dev.g8dadea6` or newer release of the ReXGlue SDK.
* Put your your own legally owned game's XEX file into `extracted`.
* Copy the path to `rexglue` or `rexglue.exe` from the downloaded SDK, then in the downloaded and *extracted* `project-eleven` archive, run `rexglue --verbose --log-file ../logs/recomp.log codegen`
* After codegen is successful, run `cmake --preset linux-amd64-relwithdebinfo -DCMAKE_PREFIX_PATH=/path/to/rexglue-sdk` to configure (be sure to select your platform), if not sure, check `CMakePresets.json`)
* Build the code with `cmake --build out/build/linux-amd64-relwithdebinfo` (Again, be sure to select your platform)
* The compiled executable will be inside `out/build/linux-amd64-relwithdebinfo` (or what your platform was).

### Windows setup
`cmake --preset win-amd64-relwithdebinfo -DCMAKE_PREFIX_PATH=D:\Projects\rexglue-sdk-0.8.1.68-dev.g8dadea6-win-amd64\win-amd64 -DCMAKE_MAKE_PROGRAM=D:\Code-projects\ninja-win\ninja.exe`

`cmake --build out/build/win-amd64-relwithdebinfo`


### Post-compilation tasks
You will need to copy over the dependency libraries from `linux-amd64/lib` (on linux) or from `win-amd64/bin` (on windows).

|Dependency         |Library Name       |Remarks                                           |
|-------------------|------------------|--------------------------------------------------|
|linux-tracy        |libTracyClient.so |no append: release `d`: debug `rd`: relwithdebinfo|
|linux-rexruntime   |librexruntime.so  |no append: release `d`: debug `rd`: relwithdebinfo|
|linux-xenosplugin  |librexgpu-xenos.so|no append: release `d`: debug `rd`: relwithdebinfo|
|windows-tracy      |TracyClient.dll   |no append: release `d`: debug `rd`: relwithdebinfo|
|windows-rexruntime |rexruntime.dll    |no append: release `d`: debug `rd`: relwithdebinfo|
|windows-xenosplugin|rexgpu-xenos.dll  |no append: release `d`: debug `rd`: relwithdebinfo|
