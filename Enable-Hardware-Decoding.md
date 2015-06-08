## User

### VA-API

Install vainfo libva-dev, libva-intel-vaapi-driver(intel gpu), xvba-va-driver(ATI), vdpau-va-driver(NVIDIA)

If vainfo works, then QtAV should work with VA-API

### CUDA

#### Linux

nvidia-331 works

#### Windows

Install latest nvidia driver.


### DXVA



## Developer

### Build

### Code

CUDA:

    QVaraiantHash cuda_opt;
    cuda_opt["surfaces"] = 0; //key is property name, case sensitive
    QVariantHash opt;
    opt["CUDA"] = cuda_opt; //key is decoder name, case sensitive
    player.setOptionsForVideoCodec(opt);


VA-API:

    QVaraiantHash va_opt;
    cuda_opt["display"] = "GLX"; //"GLX", "X11", "DRM"
    QVariantHash opt;
    opt["VAAPI"] = va_opt; //key is decoder name, case sensitive
    player.setOptionsForVideoCodec(opt);

## Copy Mode

Copy mode for GPU decoders was introduced since 1.5.0. Copy mode can be `ZeroCopy`, `LazyCopy`, `OptimizedCopy` and `GenericCopy`.

- ZeroCopy: No data read back from GPU. Directly render the decoded data on GPU. It's the most efficient way. Now it's supported by 
  * VA-API with libva-x11 and libva-glx
  * VDA
  * DXVA with ANGLE. (Desktop OpenGL is not stable now)
- LazyCopy: Used in VDA
- OptimizedCopy: Use SSE4.1 for x86 used by DXVA and VA-API(VDA crashes), and NEON for CedarV. SSE4.1 does not work for some GPUs, e.g. NVIDIA GS8400
- GenericCopy: Use memcpy