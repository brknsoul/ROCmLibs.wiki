### Instructions for adding items to the PATH Environment Variable

To quickly open the Environment Variables dialog; 
- Hold Win + R to open the Run dialog
- Paste `rundll32 sysdm.cpl,EditEnvironmentVariables` in there and hit [Ctrl]+[Shift]+[Enter]  
_(Important Note: Be sure to hold [Ctrl] and [Shift] while hitting [Enter]. This will open Environment Variables in Admin Mode, so we can edit System Variables.)_

The Environment Variables dialog will pop open.  

In the bottom set of variables, find PATH, and click the bottom Edit button.

![00000-20240227094104--](https://github.com/brknsoul/ROCmLibs/assets/1969381/d7cbe16a-54b1-44e9-8b85-f453b4fa6f5e)


In the new dialog box that opens, click "New" and type or paste the required path, hit [Enter], then click OK, and OK again in the previous box.

![00001-20240227094226--](https://github.com/brknsoul/ROCmLibs/assets/1969381/8f634527-cd03-4311-9a40-49f02e467651)

You're all done!

Be sure to close any open Command or Terminal windows and re-open them to have the new Path take effect.