# vgl (Virtual Globe Library)

vgl is a lightweight, open-source C++ library for rendering a virtual globe inside an existing
application, behind a C API. It streams level-of-detail terrain and imagery on the WGS84
ellipsoid and draws it through backends for OpenGL / OpenGL ES, Direct3D 11 and Ogre.

This wiki holds guides and notes that sit alongside the code. The specifications live in the
repository, next to the code they describe, and are the source of truth:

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
