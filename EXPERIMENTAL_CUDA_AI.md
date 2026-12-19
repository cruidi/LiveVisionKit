# Experimental CUDA tracker

This GPL-3.0-or-later fork remains free and open source, preserving the
original LiveVisionKit copyright and license. It does not include an AI model.

Build with `-DLVK_ENABLE_CUDA=ON` and point `OPENCV_BUILD_PATH` at an OpenCV
build with CUDA and the contrib cudaoptflow module. Normal builds default OFF.
The experimental path uploads the existing tracking frames and points to
CUDA, performs sparse LK matching, downloads correspondences, and retains
the existing mesh estimation and smoothing. If a CUDA device or operation
fails, the tracker falls back to its original OpenCV path for that instance.

This remains a prototype; OpenCL-to-host-to-CUDA copies can negate acceleration.
No claims of speed, compatibility, or production readiness yet. Validate
default and CUDA builds against a supported OBS version, camera vibration,
intentional pans and mesh deformation. CUDA runtime redistribution is not
included.

Neural flow evaluation is being developed separately in
https://github.com/cruidi/obs-stabilizer/tree/experimental/cuda-ai.
Before integrating, review model and dependency licenses and demonstrate
live latency and quality. Do not copy GPL-3.0-only code into GPL-2.0-only code.
