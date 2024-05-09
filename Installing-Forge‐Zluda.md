## Installing lshqqytiger's AMD GPU Forge fork  

https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge  
  
<Super Terse Mode>  
  
- Install HIP SDK 5.7  
- Extract ROCmLibs.7z (or an optimised one) to `C:\Program Files\AMD\ROCm\5.7\bin\rocblas\library`, overwriting files.  
- Open command prompt/terminal where you want to install  
- Run `git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge`  
  
- Edit `webui-user.bat` with notepad.  
- Change `set COMMANDLINE_ARGS=` to;  
`set COMMANDLINE_ARGS=--zluda --skip-torch-cuda-test --theme dark`  
  
- Save and exit.  
  
- Run `wewbui-user.bat`  