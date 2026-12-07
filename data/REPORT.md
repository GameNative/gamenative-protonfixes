# protonfixes import report

- umu-protonfixes commit: `ab319e85c5745a45bfb6ee8588e536dd57e196b8`
- winetricks commit: `f3890f670867b5ffbc3938726db45c0f7d16c8ba`
- upstream fix files: 483 (366 real files, 117 symlinks; `__init__.py` is not imported; each `default.py` becomes `<store>/default.json`)
- documents written: 484 (366 canonical, 118 aliases)
- coverage: full 477, partial 5, none 2
- coverage from the converter alone (before overrides): full 464, partial 9, none 11
- hand-ported overrides: 13 files, 12 applied to 16 documents
- full documents whose verbs are all supported too: 416

## Documents per store

| store | documents | canonical | aliases | full | partial | none |
|---|---|---|---|---|---|---|
| battlenet | 1 | 0 | 1 | 1 | 0 | 0 |
| egs | 27 | 6 | 21 | 27 | 0 | 0 |
| gog | 79 | 27 | 52 | 79 | 0 | 0 |
| humble | 1 | 0 | 1 | 1 | 0 | 0 |
| steam | 320 | 301 | 19 | 314 | 4 | 2 |
| ubisoft | 7 | 0 | 7 | 7 | 0 | 0 |
| umu | 43 | 30 | 13 | 42 | 1 | 0 |
| zoomplatform | 6 | 2 | 4 | 6 | 0 | 0 |

## Unsupported step reasons (canonical documents)

| count | reason |
|---|---|
| 2 | depends on an unsupported condition: any() over a runtime iterable |
| 1 | Path.open() |
| 1 | Path.glob() with a recursive or runtime pattern |
| 1 | reads the host file /proc/cpuinfo |
| 1 | subscript of Module |
| 1 | calls os.listdir() |
| 1 | calls shutil.copyfileobj() |
| 1 | Raise statement |

## Partial and none documents

| document | coverage | name | reasons |
|---|---|---|---|
| steam/1293160 | none | The Medium | Path.open(); Path.glob() with a recursive or runtime pattern |
| steam/1382330 | none | Persona 5 Strikers | reads the host file /proc/cpuinfo |
| steam/231430 | partial | Company Of Heroes 2 | depends on an unsupported condition: any() over a runtime iterable |
| steam/23460 | partial | Ceville | subscript of Module |
| steam/40970 | partial | Stronghold Crusader HD | calls os.listdir() |
| steam/582660 | partial | Black Desert Online | calls shutil.copyfileobj(); Raise statement |
| umu/umu-582660 (alias of steam/582660) | partial | Black Desert Online | calls shutil.copyfileobj(); Raise statement |

## Hand-ported overrides (`tools/protonfixes/overrides/`)

| override | status | documents | coverage (converter → override) |
|---|---|---|---|
| steam/1382330 | stale | 0 |  |
| steam/1873170 | applied | 1 | full → full |
| steam/2229850 | applied | 1 | full → full |
| steam/2246340 | applied | 1 | none → full |
| steam/257420 | applied | 1 | full → full |
| steam/312060 | applied | 1 | partial → full |
| steam/345610 | applied | 2 | none → full |
| steam/3590 | applied | 1 | partial → full |
| steam/39210 | applied | 1 | partial → full |
| steam/409090 | applied | 1 | partial → full |
| steam/429720 | applied | 1 | none → full |
| steam/452440 | applied | 4 | none → full |
| umu/umu-endfield | applied | 1 | none → full |

`stale` means the upstream file changed since the override was written (its `upstreamSha256` no longer matches), so the converter output is used until the override is reviewed.

## Winetricks verbs

### dll (68)

`cnc_ddraw`*, `crypt32`*, `d3dcompiler_42`*, `d3dcompiler_43`*, `d3dcompiler_46`*, `d3dcompiler_47`*, `d3dx10`*, `d3dx10_43`, `d3dx11_42`, `d3dx11_43`*, `d3dx9`*, `d3dx9_24`, `d3dx9_25`, `d3dx9_26`, `d3dx9_27`, `d3dx9_28`, `d3dx9_29`, `d3dx9_30`, `d3dx9_31`*, `d3dx9_32`, `d3dx9_33`, `d3dx9_34`, `d3dx9_35`, `d3dx9_36`, `d3dx9_37`, `d3dx9_38`, `d3dx9_39`, `d3dx9_40`, `d3dx9_41`*, `d3dx9_42`*, `d3dx9_43`*, `d3dxof`*, `dgvoodoo2`*, `directmusic`*, `directplay`*, `dmband`*, `dmcompos`, `dmime`*, `dmloader`*, `dmscript`, `dmstyle`*, `dmsynth`*, `dmusic`*, `dsound`*, `dswave`*, `gdiplus`*, `l3codecx`*, `mfc100`, `mfc110`, `mfc120`, `mfc140`*, `mfc42`*, `mfc80`*, `mfc90`*, `msxml3`*, `msxml6`, `ole32`*, `oleaut32`*, `quartz`, `ucrtbase2019`*, `urlmon`*, `usp10`*, `vcrun6`, `wininet`*, `xact`*, `xact_x64`*, `xaudio29`*, `xliveless`*

### font (22)

`allfonts`*, `andale`, `arial`*, `cjkfonts`, `comicsans`, `corefonts`*, `courier`*, `fakechinese`*, `fakejapanese`, `fakejapanese_ipamona`*, `fakekorean`, `georgia`, `impact`, `lucida`*, `pptfonts`*, `segoe_script`*, `sourcehansans`*, `tahoma`*, `times`, `trebuchet`*, `verdana`*, `webdings`

### registry (16)

`csmt=force`, `csmt=off`, `csmt=on`, `fontsmooth=bgr`, `fontsmooth=disable`, `fontsmooth=gray`, `fontsmooth=rgb`, `hidewineexports=enable`*, `nocrashdialog`, `renderer=gdi`, `renderer=gl`, `renderer=no3d`, `renderer=vulkan`, `videomemorysize=1024`, `videomemorysize=2048`, `videomemorysize=512`

### winver (9)

`vista`, `win10`*, `win11`, `win2k`, `win7`*, `win8`, `win81`, `win98`, `winxp`*

### premark (9)

`vcrun2005`, `vcrun2008`*, `vcrun2010`*, `vcrun2012`, `vcrun2013`*, `vcrun2015`*, `vcrun2017`*, `vcrun2019`*, `vcrun2022`*

### unsupported (40)

| verb | used by fixes | reason |
|---|---|---|
| cncnet_ra2 | yes | runs an installer under Wine: start.exe /exec /WCACHE/cncnet_ra2/CnCNet5_YR_Installer.exe |
| directx9 | no | winetricks marks it a deprecated no-op; use the individual d3dx verbs |
| dotnet10 | no | runs an installer under Wine: dotnet-runtime-10.0.0-win-x86.exe /quiet |
| dotnet20 | yes | runs an installer under Wine: NetFx64.exe /q /c:install.exe /q |
| dotnet20sp2 | no | runs an installer under Wine: WINE NetFx20SP2_x86.exe /q |
| dotnet35 | yes | runs an installer under Wine: WINE dotnetfx35.exe /lang:ENU |
| dotnet35sp1 | yes | runs an installer under Wine: WINE dotnetfx35.exe /lang:ENU |
| dotnet40 | yes | runs an installer under Wine: WINE dotNetFx40_Full_x86_x64.exe /q |
| dotnet45 | yes | runs an installer under Wine: WINE dotnetfx45_full_x86_x64.exe /q |
| dotnet452 | no | runs an installer under Wine: WINE NDP452-KB2901907-x86-x64-AllOS-ENU.exe /q |
| dotnet462 | yes | runs an installer under Wine: WINE NDP462-KB3151800-x86-x64-AllOS-ENU.exe /sfxlang:1027 |
| dotnet472 | no | runs an installer under Wine: WINE NDP472-KB4054530-x86-x64-AllOS-ENU.exe /sfxlang:1027 |
| dotnet48 | yes | runs an installer under Wine: WINE ndp48-x86-x64-allos-enu.exe /sfxlang:1027 |
| dotnet6 | no | runs an installer under Wine: dotnet-runtime-6.0.36-win-x86.exe /quiet |
| dotnet7 | no | runs an installer under Wine: dotnet-runtime-7.0.20-win-x86.exe /quiet |
| dotnet8 | no | runs an installer under Wine: dotnet-runtime-8.0.12-win-x86.exe /quiet |
| dotnet9 | no | runs an installer under Wine: dotnet-runtime-9.0.14-win-x86.exe /quiet |
| dotnetcore3 | yes | runs an installer under Wine: dotnet-runtime-3.1.10-win-x86.exe /quiet |
| dotnetdesktop10 | yes | runs an installer under Wine: windowsdesktop-runtime-10.0.0-win-x86.exe /quiet |
| dotnetdesktop6 | yes | runs an installer under Wine: windowsdesktop-runtime-6.0.36-win-x86.exe /quiet |
| dotnetdesktop8 | no | runs an installer under Wine: windowsdesktop-runtime-8.0.12-win-x86.exe /quiet |
| dotnetdesktop9 | yes | runs an installer under Wine: windowsdesktop-runtime-9.0.7-win-x86.exe /quiet |
| eossdk | yes | the EOS SDK archive is 580 MB and its installer only adds the Epic overlay service |
| gui | yes | opens the interactive winetricks GUI |
| hidewineexports=disable | no | needs the wine-staging HideWineExports patch, which our Wine builds do not have |
| icodecs | no | the Indeo codec installer needs a GUI and registers drivers under Wine |
| ie8 | yes | Internet Explorer 8 needs its own installer and the Windows 7 SP1 update |
| mdx | yes | Managed DirectX needs its assemblies registered in the .NET GAC by the DirectX installer |
| msxml4 | no | runs an installer under Wine: msiexec /i msxml.msi |
| openal | yes | runs an installer under Wine: /WTMP/oalinst.exe /silent |
| physx | yes | runs an installer under Wine: PhysX_9.23.1019_SystemSoftware.exe /s |
| powershell | yes | PowerShell Core needs its MSI run under Wine |
| sound=alsa | yes | audio driver is fixed on Android |
| sound=disabled | no | audio driver is fixed on Android |
| sound=pulse | no | audio driver is fixed on Android |
| ubisoftconnect | yes | runs an installer under Wine: UbisoftConnectInstaller.exe /S |
| videomemorysize=default | no | registry: registry value deletion |
| webview2 | yes | the WebView2 runtime installer does not work under Wine on Android |
| xna31 | yes | runs an installer under Wine: msiexec /quiet /i |
| xna40 | yes | runs an installer under Wine: msiexec /quiet /i |

`*` = referenced by at least one fix.

## Verb classes

| class | verbs | used by fixes |
|---|---|---|
| component | 58 | 31 |
| registry | 28 | 4 |
| download | 33 | 25 |
| offline_installer | 29 | 17 |
| exec | 5 | 5 |
| skip | 11 | 8 |

### Byte-range downloads

| verb | slices (MB) |
|---|---|
| crypt32 | 54, 62, 35 |
| gdiplus | 31, 55 |
| msxml3 | 82, 84 |
| oleaut32 | 59, 68 |
| urlmon | 12, 17, 40, 16 |
| usp10 | 13, 20 |
| wininet | 56, 29, 40, 16 |

### Offline installers

| verb | used by fixes | layout | requires tools | 7z dictionary |
|---|---|---|---|---|
| dotnet10 | no | yes | cabextract | - |
| dotnet20 | yes | no | - | - |
| dotnet20sp2 | no | no | - | - |
| dotnet35 | yes | no | - | - |
| dotnet35sp1 | yes | no | - | - |
| dotnet40 | yes | yes | 7zz, cabextract | 64 MB |
| dotnet45 | yes | yes | 7zz, cabextract | 64 MB |
| dotnet452 | no | yes | 7zz, cabextract | 512 MB |
| dotnet462 | yes | yes | 7zz, cabextract | 512 MB |
| dotnet472 | no | yes | 7zz, cabextract | 512 MB |
| dotnet48 | yes | yes | 7zz, cabextract | 512 MB |
| dotnet6 | no | yes | cabextract | - |
| dotnet7 | no | yes | cabextract | - |
| dotnet8 | no | yes | cabextract | - |
| dotnet9 | no | yes | cabextract | - |
| dotnetcore3 | yes | yes | cabextract | - |
| dotnetdesktop10 | yes | yes | cabextract | - |
| dotnetdesktop6 | yes | yes | cabextract | - |
| dotnetdesktop8 | no | yes | cabextract | - |
| dotnetdesktop9 | yes | yes | cabextract | - |
| msxml4 | no | yes | - | - |
| vcrun2005 | no | yes | - | - |
| vcrun2012 | no | yes | - | - |
| vcrun2015 | yes | yes | - | - |
| vcrun2017 | yes | yes | - | - |
| vcrun2019 | yes | yes | - | - |
| vcrun2022 | yes | yes | - | - |
| xna31 | yes | yes | - | - |
| xna40 | yes | yes | - | - |

### Skipped

| verb | used by fixes | reason |
|---|---|---|
| allfonts | yes | installs every winetricks font (over 1 GB of downloads) |
| directx9 | no | winetricks marks it a deprecated no-op; use the individual d3dx verbs |
| eossdk | yes | the EOS SDK archive is 580 MB and its installer only adds the Epic overlay service |
| gui | yes | opens the interactive winetricks GUI |
| hidewineexports=disable | no | needs the wine-staging HideWineExports patch, which our Wine builds do not have |
| hidewineexports=enable | yes | needs the wine-staging HideWineExports patch, which our Wine builds do not have |
| icodecs | no | the Indeo codec installer needs a GUI and registers drivers under Wine |
| ie8 | yes | Internet Explorer 8 needs its own installer and the Windows 7 SP1 update |
| mdx | yes | Managed DirectX needs its assemblies registered in the .NET GAC by the DirectX installer |
| powershell | yes | PowerShell Core needs its MSI run under Wine |
| webview2 | yes | the WebView2 runtime installer does not work under Wine on Android |

## Non-Steam fixes without a store id in umu-database (umu id used as id)

- gamefixes-zoomplatform/umu-12810.py
- gamefixes-battlenet/umu-292030.py
- gamefixes-egs/umu-50620.py
- gamefixes-gog/umu-50620.py
- gamefixes-gog/umu-955050.py
