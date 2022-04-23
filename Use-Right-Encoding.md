Encoding is the way different characters are stored in your files. You have to use compatible encoding for your system.  

>WordPad or Notepad on Windows is broken and causes issues, please do not use them! 

Our plugin saves files like `settings.yml` in a format called UTF-8. You must use this encoding, especially if you are using characters like smileys, symbols or non-English characters in your files.  

## Windows
### Special note on startup flags
If you're experiencing unicode letters turned into garbage, even when regenerating files clean, try using the following flag in your server starting parameters:  
`-Dfile.encoding=UTF-8`  

An example bat file for windows might look like this:  
``` BATCH
java -Xms2G -Dfile.encoding=UTF-8 -jar paper-1.18.8.jar -nogui
PAUSE
```

On Windows, using [Notepad++](https://notepad-plus-plus.org/downloads/) for editing your configuration is strongly recommended. It's extremely lightweight, tiny and loads up lightning fast.  

Most Windows systems accept the UTF-8 (without BOM) encoding. ANSI does not support Unicode and may break files. You may need to play around to find what encoding works. To check your encoding, look in the bottom right of Notepad++ OR select "Encoding" at the top menu bar. 

**Important**: On some machines, Unicode (smileys, icons, special letters) simply won't work and turn into garbage regardless your efforts. Unfortunately this is an operating system problem.  

## MacOS

We recommend using Sublime Text for altering files. It should detect and use the right encoding automatically. You don't have to move a finger!  
