## Embedding media
Include it in the source file with the IncludeMedia(resource,ext) macro  
Change the Makefile to include resource.ext during linking (add resource.ext files separated by spaces after "resources=") 

## Example using media
Suppose you include test_image.png (with IncludeMedia(test_image,png)) as a sprite.  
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
