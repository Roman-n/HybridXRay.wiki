### Supported configurations:
- `Debug` - Building the engine and editors on a debug configuration.
- `Release` - Building the engine and editors on the release configuration.
- `ReleaseNoEditor` - Building the engine on the Release configuration, but without editors.
- Only `x64` is supported, I see no point in supporting `x32(x86)`.

## Building:

To build HybridXRay, Visual Studio 2022 Community is recommended, but Visual Studio 2019 Community (or Visual Studio 2017 Community) is sufficient.

### You will need the following packages which you can install via Visual Studio Installer:
   * C++ workload
   * Universal C Runtime for Windows
   * Windows Universal CRT SDK
   * Windows SDK 10.0
   * C++/CLI support for build tools version 143 (or 142 or 141)
   * NuGet Package Manager
   * MSVC Version 143 - C++ Build Tools for VS 2022 for x64.
       * Or MSVC version 142 - C++ Build Tools for VS 2019 for x64.
       * Or MSVC version 141 - C++ Build Tools for VS 2017 for x64.
   * SDK for . NET Framework 4.6 (or newer)

You will need [special extension](https://marketplace.visualstudio.com/items?itemName=SergeyVlasov.FixFileEncoding) in order for Visual Studio to automatically save files in UTF-8 encoding. (without BOM)

## Libraries:
All the necessary libraries are already in the repository in the `SDK` folder, or in the folder `Source\External`.

## Preparation:
- Clone the repository with the command in the terminal:
```console
git clone https://github.com/Roman-n/HybridXRay.git
```
   - `SDK\Engine will not build if you download it as a ZIP-archive, or if there are Russian letters in the path.`
- Open a project `HybridXRay\Source\Engine.sln`
- Choose the required configuration `Debug | Release | ReleaseNoEditor`
- And build it through the menu `Build - Build solution`
- Check the build result. There should be a message like (the most important, the `errors: 0` part)
  - 'Debug | Release' - `========== Build: successfully: 50, with errors: 0, unchanged: 0, skipped: 2 ==========`  [~3-5 minutes]
  - 'ReleaseNoEditor' - `========== Build: successfully: 30, with errors: 0, unchanged: 0, skipped: 22 ==========` [~6-7 minutes]
     - On configurations 'Debug | Release' project compilation is disabled in solution `XrGameCS` и `XrGameSOC`, but they can be assembled by hand.
- You can copy the unpacked `gamedata` folder of the original game 'Call of Pripyat[1.6.02]' into the project folder without agreeing to replace the files.
- А также скопировать папку `rawdata` из SDK 0.7, не соглашаясь на замену файлов.
- And you can run and test the SDK right in the project folder.

## Important

* Don't use the `Debug` configuration unless you are looking for leaks, memory corruption, and other hard-to-find problems; the performance of this configuration is very poor.