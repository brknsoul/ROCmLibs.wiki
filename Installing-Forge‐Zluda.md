## Installing lshqqytiger's AMD GPU Forge fork  

https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge  
  
<Super Terse Mode>  
  
1. Install HIP SDK 5.7  
2. Go to https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html and find your GPU model.  
If your GPU model has a ✅ in both columns then skip to step 4.  
If your GPU model has an ❌ in the HIP SDK column, or if your GPU isn't listed, follow the instructions below;  
3. Extract ROCmLibs.7z (or an optimised one) to `C:\Program Files\AMD\ROCm\5.7\bin\rocblas\library`, overwriting files.  
4. Open command prompt/terminal where you want to install  
5. Run `git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge`  
  
6. Edit `webui-user.bat` with notepad.  
7. Change `set COMMANDLINE_ARGS=` to;  
`set COMMANDLINE_ARGS=--zluda --skip-torch-cuda-test --theme dark`  
  
8. Save and exit.  
  
9. Run `wewbui-user.bat`  