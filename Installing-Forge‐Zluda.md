## Installing lshqqytiger's AMD GPU Forge fork  

https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge  
  
<Super Terse Mode>  
  
1. Install HIP SDK 5.7  
2. Go to https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html and find your GPU model.  
If your GPU model has a ✅ in both columns then skip to step 3.  
If your GPU model has an ❌ in the HIP SDK column, or if your GPU isn't listed, follow the instructions below;  
    - If you have a 6700, 6700xt, or 6750xt (gfx1031) GPU, download [Optimised_ROCmLibs_gfx1031.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1031.7z?download=).  
    - If you have a 6600, 6600xt, or 6650xt (gfx1032) GPU, download [Optimised_ROCmLibs_gfx1032.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1032.7z?download=).  
    - For all other unsupported GPUs, download [ROCmLibs.7z](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.7z?download=).  
3. Open command prompt/terminal where you want to install  
4. Run `git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge`  
  
5. Navigate to the `stable-diffusion-webui-amdgpu-forge` folder
6. Edit `webui-user.bat` with notepad.  
7. Change `set COMMANDLINE_ARGS=` to;  
`set COMMANDLINE_ARGS=--zluda --skip-torch-cuda-test --theme dark`  
  
8. Save and exit.  
  
9. Run `wewbui-user.bat`  