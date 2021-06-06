Knowledge on how things in Love2D work.


The scale Factor argument of the love.graphics.draw method can be used to scale up images, it scales up the coordinate axis of the shape by a multiple of the number supplied by the scale factor argument. You can try to convert it relative to the normal scale by multiplying by the multiple. 

Scale factor shouldn't necessarily mess up the calculations if I know above, but if there are transparent parts in the original image those will get taken into account in the engine, so make sure you treat transparency around images as a hitbox.
