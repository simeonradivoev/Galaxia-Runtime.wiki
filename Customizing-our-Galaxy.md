Now that we have our basic Galaxy, the stars look a bit uniform. So we want to decrease the star count, and use a Perlin Distribution for the size.
First of all, if we are to use the Perlin distribution we need to change the size distribution curve itself. The Perlin distribution samples the distribution curve itself. For low values we want the curve to be low and for high values we want it to be hight, that means a linear curve like so:

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/star_size_distribution_curve.png)

Then let's change the size distribution type to Perlin.
The trouble with that is that the Perlin function is too uniform and our galaxy just looks like swiss cheese. So we need to change the variation size, to something like 0.5. This will make the stars seem more uniform. We will also need to also just the Frequency and amplitude of our noise like this:

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/size_distribution_perlin_properties.png)

Let's just lower the star count to 500,000 and see the result:

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/size_distribution_perlin_preview.png)

Looks good, but we have lost the bright glowing core. We can change that by adjusting the Size of our Dust particles to 7

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/larger_dust_size_preview.png)

Ah, much better, but there is something missing. I know! Let's add some larger stars. Create a new Particle Prefab with a 'Big Stars' preset and change the Count to 50,000.

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/large_stars_preview.png)

Although big stars are better, making them get bigger as they approach the arms would be much better. This is where angle distribution comes in. Choose 'Angle' as the size distribution type and adjust the curve like so:

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/large_stars_angle_size_distribution.png)

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/large_stars_angle_size_distribution_properties.png)

And here is the final result:

![](https://raw.githubusercontent.com/wiki/simeonradivoev/galaxia-runtime/Images/large_stars_angle_size_distribution_preview.png)
