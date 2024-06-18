The optimizations made to this engine are very substantial, and are a big pointer in its favor. The source code (without any content in the `content` folder) is less than 50MB, and running it yields low memory usage. 


### **Here's an example of the memory optimizations compared to Psych Engine**

Both screenshots are from loading Dadbattle on hard difficulty.

Psych:

![](https://github.com/evilfuck/images/blob/main/badmem.png)

NightmareVision:

![](https://github.com/evilfuck/images/blob/main/sigmamem.png)

***

On a smaller note, the assets folder is fully customizable and does not require a recompile for the asset changes to work. For example, if you compile a build then decide to replace the `NOTE_assets` image in the `bin` folder, it will work fully and not require a recompile like Psych Engine does.