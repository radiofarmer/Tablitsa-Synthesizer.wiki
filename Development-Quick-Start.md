## Setup Guide
1. Clone [my fork](https://github.com/radiofarmer/iPlug2) of iPlug2.
2. Download and install the dependencies of iPlug2 according to the instructions on the [wiki](https://github.com/iPlug2/iPlug2/wiki).
3. Download and install the Skia graphics backend according to the [iPlug2 instructions](https://github.com/iPlug2/iPlug2/tree/master/Dependencies/IGraphics). If you would like to use the NanoVG backend instead, follow the instructions "Using the default graphics backend" below.
4. If you are using Skia and want to compile with the LLVM/Clang compiler extension to Visual Studio, follow the instructions "Building with Clang" below to build library binaries which are readable by Clang.
5. If you do *not* want to build with Clang, change the compiler back to MSVC in the general project settings in the APP and VST3 release builds.

*Note:* All development has been done in MSVC, and as such the XCode projects have not been modified from their default iPlug2 state. XCode- and Mac-specific instructions for installing iPlug2 are available on the iPlug2 wiki.


## Using the default graphics backend
I have recently updated the graphics backend to Skia, which requires separate installation as a dependency of iPlug2, though scripts are provided that do this automatically. See [the iPlug2 wiki](https://github.com/iPlug2/iPlug2/wiki/03_Switching_graphics) and [IGraphics ReadMe](https://github.com/iPlug2/iPlug2/tree/master/Dependencies/IGraphics) for installation instructions. If you would like to use the default graphics backend---NanoVG---insteda, change the following line in the file `config/Tablitsa-win.props` from:

```xml
    <EXTRA_ALL_DEFS>IGRAPHICS_SKIA;IGRAPHICS_CPU</EXTRA_ALL_DEFS>
```
to:

```xml
    <EXTRA_ALL_DEFS>IGRAPHICS_NANOVG;IGRAPHICS_GL2</EXTRA_ALL_DEFS>
```

## Building with Clang
The Release versions of Tablitsa can be built with the Clang LLVM compiler (I use the MSVC LLVM extension), which is supposed to provide the best performance when using intrinsic functions via the `vectorclass` library. There are a few C-style casts in iPlug2 which throw errors during Clang compilation, and these are replaced by C++ static casts in my fork of iPlug2.

If you want to build Tablitsa with clang *and* use the Skia Graphics backend (now the default) in Visual Studio, you will need to build the static libraries in a form recognizable by Clang, as by default the `.obj` files produced are only recognizable by the MSVC compiler. To produce Clang-readable `.obj` files, do the following:
1. Download Skia libraries according to the [iPlug2 instructions](https://github.com/iPlug2/iPlug2/tree/master/Dependencies/IGraphics).
2. Open `IGraphicsLibraries.sln` in the `iPlug2/Dependencies/IGraphics` folder.
3. For all projects in the solution:

    i. Change the compiler to Clang (may not be strictly necessary)

    ii. **Disable** Link-Time Code Generation
4. Rebuild the solution.

## Features you might want to modify
* **The oversampling rate:** In `TablitsaOscillator.h`, change the `OVERSAMPLING` macro. The value should be greater than 1 (which indicates no oversampling). If you don't want any oversampling but you do want vector processing, you will have to modify the version of the oscillator process function that uses intrinsic functions (`ProcessOversamplingVec4`).
* **The anti-aliasing filter coefficients:** In `Filter.h`, find the members of the Chebyshev anti-alisasing filter. The `mSOS` ("second order series") is a vector of second-order biquad filters whose constructors take filter coefficients in the order `b0, b1, b2, a1, a2`. The default implementation has its cutoff frequency at 0.5 (normalized), which assumes 2x oversampling. The filter coefficients correspond to those in the signal diagram of the Direct Form II version of the biquad filter as illustrated on [Wikipedia](https://en.wikipedia.org/wiki/Digital_biquad_filter#Direct_form_2). The negative signs applied to the feedback (a) coefficients should *not* be included in the initializer list. They are applied during initialization, and you don't need to work about them if you just want to adjust the coefficients.