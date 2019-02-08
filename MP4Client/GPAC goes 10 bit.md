[**HOME**](Home) » [**MP4Client**](MP4Client-Configuration) » 10bit support

We have introduced support for 10 bit HEVC profile in GPAC, using the great [openHEVC decoder](https://github.com/OpenHEVC). Doing so, we also introduced support for 10 bit display. The support requires a graphics card capable of driving a 10 bit display; this support is usually enabled via the control application of your GPU. Do not worry, 10-bit video will still show in 8 bit if your graphics card doesn't handle 10 bit output !

The setup currently requires manual configuration of the player. Edit the GPAC configuration file and set the following keys:

```ini
[Compositor]
OpenGLMode=always

[Video]
GLNbBitsPerComponent=10

[Systems]
Output8bit=no
```

You can also enable it from the command line:

```
MP4Client -opt Compositor:OpenGLMode=always -opt Video:GLNbBitsPerComponent=10 -opt Systems:Output8bit=no
```

This has only been successfully tested on windows, using the "DirectX Video Output" module of GPAC. It has been tested on a ATI FirePro W5000 GPU but should work the same on other ATI models or NVidia ones.

Support for 10 bit is also enabled on X11 (same config) but doesn't seem to work with the FirePro W5000.

We welcome any feedback you may give on the compatibility of GPAC's 10bit support on any GPUs !

