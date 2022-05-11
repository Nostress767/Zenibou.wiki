### Embedding media:
Include it in the source file with the IncludeMedia(resource,ext) macro  
Change makefile to include resource.o during linking (add resource.o files separated by spaces after "resources=") 

### Example using media: 
Supose you include test_image.png (with IncludeMedia(test_image,png) as test_image.o) as a sprite.  
You can load it like this:

```c
// Last two parameters are the starting 'x' and 'y' coordinates for the sprite.
Sprite test = AllocSprite(MediaStart(test_image,png), MediaSize(test_image,png), 0, 0);
// Do whatever, e.g. drawing:
DrawSprite(&test);
// ... Continue doing whatever
FreeSprite(&test);
// Sprite is freed and cannot be used anymore (load it again if you want to use it)
```

Creating embeddable media object example on Windows (10+)
--------------
Open (double click) open_venv.bat

On the Dev Environment, simply run:

    objcopy -I binary -O pe-i386 -B i386 resource.ext resource.o

Creating embeddable media object example on GNU/Linux
--------------
Assuming you have objcopy installed:

    objcopy -I binary -O elf32-i386 -B i386 resource.ext resource.o

----------

To use the 64-bit versions, you need to have the 64-bit version of the objcopy command.  
It should be available by default on linux.  
On Windows (10+) you can get the 64-bit version of the [w64devkit](https://github.com/skeeto/w64devkit)
