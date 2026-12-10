# Norwegian adaptation to DynAdjust

## Windows and vcpkg

Follow the instructions in [building page](resources/BUILDING.md).

Otherwise, you also need to install *OpenBlas* by vcpkg. You can do this by running the following command in the command prompt:

```
vcpkg install openblas:x64-windows
vcpkg integrate install
```

After that, run the following command to build *DynAdjust*:

```
cmake -G "Visual Studio 17 2022" -A x64 -D USE_MKL=OFF -D CMAKE_TOOLCHAIN_FILE="C:/vcpkg/scripts/buildsystems/vcpkg.cmake" -S dynadjust -B build
cmake --build build --config Release --parallel
```

Then, set your PATH environment variable to include the path to the DynAdjust executable, which is located in the `build/Release` or in `bin` folder.
It depends on how DynAdjust is built.

To build the *DynAdjust* by CMake is also an alternative. 


```
md build
cmake -S dynadjust -B build
cmake --build build --parallel
```

## Setting up the Norwegian geoid model

Geokassa...

```


```

## Setting up sample data for a Norwegian geodetic network

```
cd sampleData
import -n etrs89 etrs89.stn etrs89.msr -r ETRS89-NOR -g HREF2025A_NN2000_EUREF89.gsb --single-xml-file --export-xml-files
adjust etrs89 --output-adj-msr --constraints 211300470,CCC
```

Otherwise if you have stations and measurements at xml file run instead. The parameter *export-xml-stn-file* in *dnaproj* has to be changed to *yes*.

```
import -n etrs89 etrs89.xml -r ETRS89-NOR
geoid etrs89 -g HREF2025A_NN2000_EUREF89.gsb
adjust etrs89 --output-adj-msr
```

When station, measurement and geoid are imported, it is possible to run the same network adjustment. By editing *etrs89.dnaproj*, you can also editing and change the adjustment parameters.

```
dynadjust -p etrs89.dnaproj --import --geoid --adjust
```

### Plotting

Install *gmt*...


```
plot -n etrs89 --title "Svinesti" --label-constraints --label-stations --map-projection 0 --plot-msr-types GASVLXY --positional-uncertainty --label-font-size 10 --error-ellipses --compute-corrections
```
