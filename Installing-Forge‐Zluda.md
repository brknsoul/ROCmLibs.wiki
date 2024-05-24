
This guide assumes you have [git and python](https://github.com/vladmandic/automatic/wiki/Installation#install-python-and-git) installed, and are comfortable using the command prompt, navigating Windows Explorer, renaming files and folders, and working with 7-zip files.

_(Note: You may have to install [7-Zip](https://www.7-zip.org/) to unzip the .7z files.)_  

## Installing lshqqytiger's AMD GPU Forge fork  

https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge  
  
1. Install HIP SDK 5.7.1 from https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html
2. Go to https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html and find your GPU model.  
  - If your GPU model has a ✅ in both columns then skip to step 5.  
  - If your GPU model has an ❌ in the HIP SDK column, or if your GPU isn't listed, follow the instructions below;  
    - If you have a 6700, 6700xt, or 6750xt (gfx1031) GPU, download [Optimised_ROCmLibs_gfx1031.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1031.7z?download=).  
    - If you have a 6600, 6600xt, or 6650xt (gfx1032) GPU, download [Optimised_ROCmLibs_gfx1032.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1032.7z?download=).  
    - For all other unsupported GPUs, download [ROCmLibs.7z](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.7z?download=).
4. Extract the downloaded file to `C:\Program Files\AMD\ROCm\5.7\bin\rocblas\library`, overwriting files.
5. Open command prompt/terminal where you want to install.
6. Run `git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge`
7. Navigate to the `stable-diffusion-webui-amdgpu-forge` folder.
8. Edit `webui-user.bat` with notepad.
9. Change `set COMMANDLINE_ARGS=` to;  
`set COMMANDLINE_ARGS=--zluda --theme dark`  
9. Save and exit.
10. Run `webui-user.bat`

### Note
The very first generation will take a while, and it will seem that Forge isn't doing anything. Zluda is creating a one-time database, which can take a few minutes. Be patient and your generation will eventually start. This only happens once and subsequent generations will be much quicker.

## Troubleshooting

#### ImportError: cannot import name 'Undefined' from 'pydantic.fields' (.\venv\lib\site-packages\pydantic\fields.py)

This error is caused by insightface installing modules that are "too new".  
We'll counter this by manually installing insightface, and then specific versions of these modules.  

Open command prompt in `stable-diffusion-webui-amdgpu-forge` folder.

Run these command one after the other;
```
venv\Scripts\activate
pip install insightface
pip install albumentations==1.4.3
pip install pydantic==1.10.15
```
Close command prompt and run webui-user.bat again.