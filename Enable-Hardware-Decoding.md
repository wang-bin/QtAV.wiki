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