- How to display a single image

  `vo->receive(VideoFrame(qt_image));`. Main event loop is required to show the image. So if you want to show when startup, you can `QTimer::singleShot(0, [=](){vo->receive(VideoFrame(qt_image));});`