<style>
/* { font-family: "Arial Light", Arial, Helvetica, Sans }*/
thead th {
    background-color:rgb(240,240,255)
}
a[href^="//"]:after, a[href*="://"]:after {
    font-size: 0.6em; vertical-align: super; content: '\a0\1f30f'
}
</style>

# Game Dev Libraries and Tools

A collection of useful libraries and tools for game development.  Below is a
table highlighting the libraries, their licenses, and approximate compiled size
(in case of constraints).  Following that is a full listing of the libraries
with a brief description and links to downloads and documentation.

I began putting this together for my own use, to have a central location where
I could choose and compare libraries rather than continually looking up each
one &ldquo;in the wild.&rdquo;  While these were primarily selected for their
usefulness in games, many are applicable to other software as well.

The greater part of these libraries are free open-source (FOSS) with various
licenses including zlib, BSD, MIT, and GPL; most of these are included in this
repository as Git submodules if possible.  A few have proprietary licenses;
these are *not* included, but are linked to in the listing below.

#### Source Repositories

The source links below reference (where possible) the official/primary source
repository for each project, many of which are on GitHub.  Additionally, if a
project has a mirror on GitHub (or elsewhere for projects whose primary source
is GitHub) &ndash; even an unofficial one, as long as it is kept reasonably
up-to-date &ndash; that is also listed.

The included submodules reference the GitHub repositories if available.

--------------------------------------------------------------------------------

## Feature summary

<!--
&nbsp;
&#xa0;
&#160;

&ndash;
&#x2013;
&#8211;
-->

| Group             | Library           | License       |              Size |
| :---------------- | :---------------- | :------------ | ----------------: |
| **Core**          |                   |               |                   |
|                   | [SDL2]            | zlib          |              5&nbsp;MB |
|                   | [SFML]            | zlib          |     100&nbsp;kB&nbsp;--&nbsp;3&nbsp;MB |
| **Graphics**      |                   |               |                   |
|                   | [OpenGL]          | *n/a*         |             *n/a* |
|                   | [GLAD]            | MIT           |                   |
|                   | [GLEW]            | BSD           |                   |
|                   | [GLLoadGen]       | MIT           |                   |
| **Audio**         |                   |               |                   |
|                   | [FMOD Studio]     | Proprietary   |                   |
|                   | [OpenAL]          | *n/a*         |             *n/a* |
|                   | [OpenAL-Soft]     | LGPL          |              2&nbsp;MB |
| **Physics**       |                   |               |                   |
|                   | [Box2D]           | zlib          |            500&nbsp;kB |
|                   | [Bullet]          | zlib          |           5&ndash;10&nbsp;MB |
| **Serialization** |                   |               |                   |
|                   | [Jansson]         | MIT           |            100&nbsp;kB |
|                   | [MessagePack]     | Boost         |            100&nbsp;kB |
|                   | [TinyXML2]        | zlib          |            200&nbsp;kB |
|                   | [YAML]            | MIT           |            150&nbsp;kB |
| **Scripting**     |                   |               |                   |
|                   | [Lua]             | MIT           |            250&nbsp;kB |
|                   | [LuaJIT]          | MIT           |            650&nbsp;kB |
|                   | [Python]          | PSF           |                   |
|                   | [Ruby]            | BSD/Other     |                   |
|                   | [mruby]           | MIT           |                   |
|                   | [Squirrel]        | MIT           |                   |
| **Networking**    |                   |               |                   |
|                   | [cURL]            | MIT           |            500&nbsp;kB |
|                   | [ENet]            | MIT           |             50&nbsp;kB |
| **Other**         |                   |               |                   |
|                   | [FANN]            | LGPL          |        100&ndash;150&nbsp;kB |
|                   | [GLM]             | MIT           |                   |
|                   | [ImGui]           | MIT           |                   |
|                   | [MicroPather]     | zlib          |                   |
|                   | [Open Steamworks] | Unknown       |                   |
|                   | [STB]             | Public        |            varies |
|                   | [Steamworks]      | Proprietary   |                   |
| **Tools**         |                   |               |                   |
|                   | [CMake]           | BSD           |             *n/a* |
|                   | [Ninja]           | Apache        |             *n/a* |
|                   | [Premake]         | BSD           |             *n/a* |
|                   | [SCons]           | MIT           |             *n/a* |

[SDL2]: #sdl2
[SFML]: #sfml
[OpenGL]: #opengl
[GLAD]: #glad
[GLEW]: #glew
[GLLoadGen]: #glloadgen
[FMOD Studio]: #fmod-studio
[OpenAL]: #openal
[OpenAL-Soft]: #openal-soft
[Box2D]: #box2d
[Bullet]: #bullet
[Jansson]: #jansson
[MessagePack]: #messagepack
[TinyXML2]: #tinyxml2
[YAML]: #yaml
[Lua]: #lua
[LuaJIT]: #luajit
[Python]: #python
[Ruby]: #ruby
[mruby]: #mruby
[Squirrel]: #squirrel
[cURL]: #curl
[ENet]: #enet
[FANN]: #fann
[GLM]: #glm
[ImGui]: #imgui
[MicroPather]: #micropather
[Open Steamworks]: #open-steamworks
[STB]: #STB
[Steamworks]: #steamworks
[CMake]: #cmake
[Ninja]: #ninja
[Premake]: #premake
[SCons]: #scons

--------------------------------------------------------------------------------

## Core

### SDL2
Provides core application services including window creation and management,
device input, event handling, basic 2D graphics, and basic audio playback.

- Website: <http://libsdl.org/>
- License: [zlib](http://www.libsdl.org/license.php)
- Source: [Website](http://hg.libsdl.org/SDL)
- Mirror: [GitHub](http://github.com/spurious/SDL-mirror)

### SFML
Provides core application services including window creation and management,
device input, event handling, accelerated 2D graphics, and buffered and
streaming audio playback, as well as advanced services such as loading image,
font, and sound files.

- Website: <http://sfml-dev.org/>
- License: [zlib](http://www.sfml-dev.org/license.php)
- Source: [GitHub](https://github.com/SFML/SFML)

--------------------------------------------------------------------------------

## Graphics

### OpenGL
API for accelerated 2D and 3D graphics.

- Website: <https://www.opengl.org/>
- License: [None](https://www.sgi.com/tech/opengl/)
- Source: [Registry](https://cvs.khronos.org/svn/repos/ogl/trunk/doc/registry/public/api/)

### GLAD
Detects and enables OpenGL extensions in a client application.

- Website: <http://glad.dav1d.de/>
- License: [MIT](https://github.com/Dav1dde/glad/blob/master/LICENSE)
- Source: [GitHub](https://github.com/Dav1dde/glad)

### GLEW
Detects and enables OpenGL extensions in a client application.

- Website: <http://glew.sourceforge.net/>
- License: [BSD](http://glew.sourceforge.net/glew.txt)
- Source: [GitHub](https://github.com/nigels-com/glew)
- Mirror: [SourceForge](git://git.code.sf.net/p/glew/code)

### GLLoadGen
Detects and enables OpenGL extensions in a client application.

- Website: <https://bitbucket.org/alfonse/glloadgen/src>
- License: [MIT]()
- Source: [BitBucket](https://bitbucket.org/alfonse/glloadgen)

--------------------------------------------------------------------------------

## Audio

### FMOD Studio
API for high-level audio management and playback.

- Website: <http://www.fmod.org/>
- License: [Proprietary](http://www.fmod.org/files/public/LICENSE.TXT)
- Source: None

### OpenAL
API for advanced 3D audio.

- Website: <https://www.openal.org/>
- License: None?
- Source: None

### OpenAL-Soft
Free, open-source implementation of OpenAL.

- Website: <http://openal-soft.org/>
- License: [LGPL](http://openal-soft.org/)
- Source: [GitHub](https://github.com/kcat/openal-soft)

--------------------------------------------------------------------------------

## Physics

### Box2D
2D physics engine.

- Website: <http://box2d.org/>
- License: [zlib](http://box2d.org/about/)
- Source: [GitHub](https://github.com/erincatto/Box2D)

### Bullet
3D physics engine.

- Website: <http://bulletphysics.org/>
- License: [zlib](https://github.com/bulletphysics/bullet3)
- Source: [GitHub](https://github.com/bulletphysics/bullet3)

--------------------------------------------------------------------------------

## Serialization

### Jansson
Library for JSON serialization.

- Website: <http://www.digip.org/jansson/>
- License: [MIT](http://www.digip.org/jansson/)
- Source: [GitHub](https://github.com/akheron/jansson)

### MessagePack
Library for compact binary object serialization.

- Website: <http://msgpack.org/>
- License: [Boost](https://github.com/msgpack/msgpack-c/blob/master/LICENSE_1_0.txt)
- Source: [GitHub](https://github.com/msgpack/msgpack-c)

### TinyXML2
Library for XML serialization.

- Website: <http://www.grinninglizard.com/tinyxml2/>
- License: [zlib](https://github.com/leethomason/tinyxml2)
- Source: [GitHub](https://github.com/leethomason/tinyxml2)

### yaml
Library for YAML serialization.

- Website: <http://www.yaml.org/>
- License: [MIT](https://github.com/yaml/libyaml)
- Source: [BitBucket](https://bitbucket.org/xi/libyaml)
- Source: [GitHub](https://github.com/yaml/libyaml)

--------------------------------------------------------------------------------

## Scripting

### Lua
Simple but expressive high-level scripting language, designed for embedding.

- Website: <http://www.lua.org/>
- License: [MIT](http://www.lua.org/license.html)
- Source: [Website](http://www.lua.org/download.html)
- Mirror: [GitHub](https://github.com/LuaDist/lua)

### LuaJIT
Lua implementation with faster VM and JIT-compiler for even more performance.

- Website: <http://luajit.org/>
- License: [MIT](http://luajit.org/luajit.html)
- Source: [Website](http://luajit.org/git/luajit-2.0.git)
- Mirror: [GitHub](https://github.com/LuaDist/luajit)

### Python
Powerful, widely-used scripting language with extensive library support.

- Website: <http://python.org/>
- License: [PSF](https://docs.python.org/3/license.html)
- Source: [Website](https://hg.python.org/cpython/)
- Mirror: [GitHub](https://github.com/python/cpython)

### Ruby
- Website: <https://www.ruby-lang.org/>
- License: [BSD](https://www.ruby-lang.org/en/LICENSE.txt)
- Source: [GitHub](https://github.com/ruby/ruby)

### mruby
Embeddable standard-compliant version of Ruby.

- Website: <http://www.mruby.org/>
- License: [MIT](https://github.com/mruby/mruby/blob/master/MITL)
- Source: [GitHub](https://github.com/mruby/mruby)

### Squirrel

- Website: <http://squirrel-lang.org/>
- License: [MIT](http://www.squirrel-lang.org/)
- Source: [SourceForge](http://sourceforge.net/projects/squirrel/)

--------------------------------------------------------------------------------

## Networking

### cURL
Library (and tool) for transparent access to internet resources.

- Website: <http://curl.haxx.se>
- License: [MIT](http://curl.haxx.se/docs/copyright.html)
- Source: [GitHub](https://github.com/bagder/curl)

### ENet
Reliable UDP network protocol.

- Website: <http://enet.bespin.org/>
- License: [MIT](http://enet.bespin.org/License.html)
- Source: [GitHub](https://github.com/lsalzman/enet)

--------------------------------------------------------------------------------

## Other

### FANN
Fast Automatic Neural Networks, useful for developing and training AIs.

- Website: <http://leenissen.dk/fann/>
- License: [LGPL](http://leenissen.dk/fann/)
- Source: [GitHub](https://github.com/libfann/fann)

### GLM
Library of vector and matrix math functions.

- Website: <http://glm.g-truc.net/>
- License: [MIT/&ldquo;Happy Bunny&rdquo;](http://glm.g-truc.net/copying.txt)
- Source: [GitHub](https://github.com/g-truc/glm)

### ImGui
Light-weight immediate mode GUI.

- Website: <http://www.patreon.com/imgui>
- License: [MIT](https://github.com/ocornut/imgui/blob/master/LICENSE)
- Source: [GitHub](https://github.com/ocornut/imgui)

### MicroPather
Generic A* solver for pathfinding.

- Website: <http://www.grinninglizard.com/MicroPather/>
- License: [zlib]()
- Source: [GitHub](https://github.com/leethomason/MicroPather)

### Open Steamworks
Reverse-engineered Steamworks API library.

- Website: <https://github.com/SteamRE/open-steamworks>
- License: Unknown (MIT? LGPL?)
- Source: [GitHub](https://github.com/SteamRE/open-steamworks)

### STB
Collection of various helpful tools for loading images and fonts, generating
Perlin noise, and more.

- Website: <https://github.com/nothings/stb>
- License: [Public domain](https://github.com/nothings/stb)
- Source: [GitHub](https://github.com/nothings/stb)

### Steamworks
API for integration with Steam platform.

- Website: <https://partner.steamgames.com/>
- License: [Proprietary](https://partner.steamgames.com/documentation/sdk_access_agreement)
- Source: None

--------------------------------------------------------------------------------

## Tools

### CMake
Powerful build script generator.

- Website: <https://cmake.org/>
- License: [BSD](https://cmake.org/licensing/)
- Source: [Website](https://cmake.org/cmake.git)
- Mirror: [GitHub](https://github.com/Kitware/CMake)

### Ninja
Ultra-fast build tool.

- Website: <https://ninja-build.org/>
- License: [Apache](https://github.com/ninja-build/ninja/blob/master/COPYING)
- Source: [GitHub](https://github.com/ninja-build/ninja)

### Premake
Build script generator based on Lua.

- Website: <https://premake.github.io/>
- License: [BSD](https://github.com/premake/premake-core/blob/master/LICENSE.txt)
- Source: [GitHub](https://github.com/premake/premake-core)

### SCons
Fully-integrated build system based on Python.

- Website: <http://www.scons.org/>
- License: [MIT](https://bitbucket.org/scons/scons)
- Source: [BitBucket](https://bitbucket.org/scons/scons)

--------------------------------------------------------------------------------

