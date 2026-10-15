# ffmpeg-nuget

Builds the `libFFmpeg-lite.{gpl2,gpl3,lgpl2,lgpl3}.native` NuGet packages: FFmpeg shared libraries for Windows x86 and x64, cross-compiled with mingw-w64 in a Linux container.

    docker build --build-arg FFMPEG_VERSION=9.0.2 -t ffmpeg-nuget .
    id=$(docker create ffmpeg-nuget) && docker cp $id:/ . # the four .nupkg files are at /

`FFMPEG_VERSION` is an upstream release tag without its leading `n`. The codec libraries come from the msys2 repository at the versions pinned in the Dockerfile.
