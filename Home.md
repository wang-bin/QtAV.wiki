Welcome to the QtAV wiki!

- [Build FFmpeg](https://github.com/wang-bin/build_ffmpeg/wiki)
- [Build QtAV](https://github.com/wang-bin/QtAV/wiki/Build-QtAV)
- [linux and OSX build log](https://travis-ci.org/wang-bin/QtAV)
- [mingw and vs2013(msbuild+nmake) build log](https://ci.appveyor.com/project/wang-bin/qtav)
- No API document now. Read headers in QtAV.h instead
- The `examples` and `tests` are helpful to understand how to use QtAV APIs
 * [tests/ao](https://github.com/wang-bin/QtAV/blob/master/tests/ao/main.cpp): AudioOutput
 * [tests/decoder](https://github.com/wang-bin/QtAV/blob/master/tests/decoder/main.cpp): decode video frames without AVPlayer
 * [tests/extract](https://github.com/wang-bin/QtAV/blob/master/tests/extract/main.cpp): use VideoFrameExtractor to get a frame of the given timestamp
 * [tests/qiodevice](https://github.com/wang-bin/QtAV/blob/master/tests/qiodevice/main.cpp): QBuffer as the video source
 * [examples/audiopipeline](https://github.com/wang-bin/QtAV/blob/master/examples/audiopipeline/main.cpp): audio playback without AVPlayer
 * [examples/filters](https://github.com/wang-bin/QtAV/tree/master/examples/filters): draw texts and images on the renderer and/or video frame using VideoFilter
 * [examples/simpletranscode](https://github.com/wang-bin/QtAV/blob/master/examples/simpletranscode/main.cpp): AVTranscode
 * [examples/videocapture](https://github.com/wang-bin/QtAV/tree/master/examples/videocapture): capture video frames when playing