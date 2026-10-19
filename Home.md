# vgl (Virtual Globe Library)

vgl is a lightweight, open-source C++ library for rendering a virtual globe inside an existing
application, behind a C API. It streams level-of-detail terrain and imagery on the WGS84
ellipsoid and draws it through backends for OpenGL / OpenGL ES, Direct3D 11 and Ogre, on
Windows, Linux, macOS, Android, iOS and in web browsers. This wiki is the integrator's guide:
how to build vgl, embed it in an application, bake data for it and serve that data.

> **Status:** vgl 1.0 is released ([release notes](https://github.com/3dgep/vgl/releases/tag/v1.0.0)). The C ABI stays
> compatible within major version 1; the
> [changelog](https://github.com/3dgep/vgl/blob/main/CHANGELOG.md) lists every change.

## Where to start

- New to vgl? Read [Getting started](Getting-Started), then [Core concepts](Core-Concepts).
- Embedding vgl in an engine with its own renderer? Read the [Render interface](Render-Interface).
- Preparing your own terrain or imagery? Read [Baker](Baker), then [Hosting packs](Hosting-Packs).

## Contents

**Getting vgl**

- [Getting started](Getting-Started): from a clone to a globe on screen
- [Building vgl](Building-vgl): presets, CMake options and dependencies
- [Installing vgl](Installing-vgl): vcpkg, Conan, release archives, CMake and pkg-config
- [Web builds](Web-Builds): Emscripten and WebGL 2
- [Mobile platforms](Mobile-Platforms): Android and iOS

**Using the library**

- [Core concepts](Core-Concepts): architecture, coordinates, depth, budgets and threading
- [Context API](Context-API): packs, layers, views, queries, statistics and attribution
- [Host interfaces](Host-Interfaces): allocators, logging, I/O and tasks
- [Defaults module](Defaults-Module): thread pool, file and HTTP readers, disk cache
- [C++ wrapper](Cpp-Wrapper): the header-only C++ API
- [Geodesy and tiling](Geodesy-and-Tiling): coordinate conversions and the tiling scheme

**Rendering**

- [Render interface](Render-Interface): writing your own backend on the core
- [OpenGL backend](OpenGL-Backend): OpenGL 3.3, OpenGL ES 3.0 and WebGL 2
- [Direct3D 11 backend](Direct3D-11-Backend)
- [Ogre backend](Ogre-Backend): Ogre 14
- [Atmosphere, stars and clouds](Atmosphere-Stars-and-Clouds)

**Data**

- [Baker](Baker): building and running vgl-bake
- [Pack format overview](Pack-Format-Overview)
- [Hosting packs](Hosting-Packs): local disk, object stores and public endpoints
- [Reference server](Reference-Server): the Caddy configuration

**Reference**

- [Samples](Samples)
- [Troubleshooting](Troubleshooting)
- [Attribution and licensing](Attribution-and-Licensing)

## Specifications

The specifications live in the repository, next to the code they describe, and are the source
of truth. The wiki summarizes them and links to them.

- [Design document](https://github.com/3dgep/vgl/blob/main/docs/design.md): requirements, architecture and decisions
- [C API conventions](https://github.com/3dgep/vgl/blob/main/docs/c-api.md)
- [Render interface](https://github.com/3dgep/vgl/blob/main/docs/render-interface.md)
- [Pack format](https://github.com/3dgep/vgl/blob/main/docs/pack-format.md)
- [Hosting packs](https://github.com/3dgep/vgl/blob/main/docs/hosting.md)
- [Packaging](https://github.com/3dgep/vgl/blob/main/packaging/README.md): vcpkg, Conan and the release archives

## Editing this wiki

The wiki is a git repository of Markdown pages, checked out in the main repository as the
`wiki` submodule. To edit it locally:

```sh
git submodule update --init wiki
cd wiki
git switch master
# edit or add pages: Page-Name.md becomes the page "Page Name"
git commit -s -m "Describe the change"
git push
```

Then record the new wiki revision in the main repository with `git add wiki` and a commit.
Pages edited on GitHub land in the same repository; `git -C wiki pull` brings them in.
