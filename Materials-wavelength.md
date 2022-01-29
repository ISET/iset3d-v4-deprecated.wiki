There are many materials provided for you in ISET3D with various properties. Sometimes it can be difficult to visualize how changing a property will change your scene. Here we introduce you to several important materials and explore their properties. Additionally, the two ways to change spectral properties of a material are shown: 

1. Assigning RGB values
1. Assigning Spectral Reflectance Values

This page uses images created in the tutorial [`t_materials_properties.m`](https://github.com/ISET/iset3d-v4/blob/dev/tutorials/materials/t_materials_properties.m). More information about the properties each material type has can be found in the [`piMaterialCreate.m`](https://github.com/ISET/iset3d-v4/blob/dev/utilities/material/piMaterialCreate.m) function. 

> A video supplement to this page based on pbrt-v3 can be found [here](https://youtu.be/-nUJBhDSeSk). Note that because it was recorded based on v3, it has a lot of references to v3-specific features such as Uber materials. So it is helpful, but no longer completely applicable for v4.

## Background Information
### Reflections
Many of the materials used in ISET3D have properties determining their reflectivity. These properties could include one or more of the 4 basic categories of reflection: diffuse, glossy specular, perfect specular, and retro-reflective. 

Diffuse reflection on a surface represents the light that is reflected uniformly in all directions. (Material type diffuse)

Glossy specular surfaces scatter light at an angle that disperses in many directions. (Material type coateddiffuse)

Perfect specular reflection is when the light is reflected at an angle in a small number of directions. (Material type conductor?)

Retro-reflective surfaces reflect the light back along the incident angle and scatter it in many directions. 

A visualization of these different surface reflections can be seen in Figure 1, taken from the [PBRT Textbook, Chapter 8](http://www.pbr-book.org/3ed-2018/Reflection_Models.html). A full description of the reflection models used in PBRT can be found there as well.

<p align="center">
<img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/reflection_models.PNG" width="60%" height="60%"> <br/> 
Figure 1: Reflection Models: (a) diffuse, (b) glossy specular, (c) perfect specular, (d) retro- reflective
</p>  

### Calculating Spectral Power Distributions
Spectral power distributions (SPDs) are used to describe radiometric quantities such as radiance. They are a distribution function that represents the amount of light at each wavelength. Importantly for this page,PBRT uses SPDs to accurately render the image's irradiance. 

As previously mentioned, there are 2 ways to assign a value to a spectrum property. The first is to assign the property RGB values. During the rendering, PBRT uses a set of basis functions based on the values to transform it into the SPD form. However, different SPDs can have the same RGB coefficients so PBRT can only make an educated guess of what the correct SPD is. This is further explained in the [PBRT Textbook, Chapter 5](http://www.pbr-book.org/3ed-2018/Color_and_Radiometry/The_SampledSpectrum_Class.html#RGBColor). On the contrary, spectral reflectance values can be directly transformed into the SPD form.  We'll see what affect this has on the images later.

### Useful Functions
In this tutorial, there are several useful functions to understand. 
* [`piMaterialCreate(materialName, 'type', materialType)`](https://github.com/ISET/iset3d-v4/blob/dev/utilities/material/piMaterialCreate.m) creates a new material. The name can be anything you'd like, but the type must be chosen from the options in the function. When new materials are made, their properties appear empty. However, when pbrt renders them, the default values are used.
* `thisR.get('material', <material>, 'propFlag value')` gets a property value of a material, where propFlag is the property's flag.
* `thisR.set('material', <material>, 'propFlag value', #)` sets a property value.
* `thisR.get('material print')` prints the material list.
* `thisR.get('to')` prints the coordinate the camera is pointing towards.
* `thisR.set('to', [x y z])` sets the coordinate the camera is pointing towards.
* `thisR.get('from')` prints the coordinate the camera is pointing from.
* `thisR.set('from', [x y z])` sets the coordinate the camera is pointing from.

#### Plotting Radiance
We will also use a sequence of functions to plot the radiance of a region of interest (ROI) in the scene, which will be explained here. After rendering a scene, we can choose a rectangle on the scene that we are interested in learning more about: 
```
% Draw a rectangle in the scene window and save the rectangles position in rect
[loc, rect] = ieROISelect(scene);
```
We can then get certain information from that region, such as the mean energy or luminance. Here we will get the mean energy:
```
% Gets the mean energy of the radiance within the ROI
radMean = sceneGet(scene, 'roimeanenergy', loc);
```

In this tutorial, we use 2 regions of interest (one in the center of the sphere and one at the edge of the sphere) to quantitatively compare scenes. This can help us better understand how the properties change the image. The ROIs saved in the code are mapped on to the sphere shown in Figure 2. Throughout the tutorial, the "center" region is referring to the rectangle in the middle of the sphere. The "fringe" region is referring to the rectangle at the outer edge of the sphere. If you choose, you may also draw your own rectangles. 

<p align="center">
<img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/sphere_ROI.PNG" width="75%" height="75%"> <br/>
Figure 2: Regions of Interest on sphere
</p>  


## Tutorial: [`t_materials_properties.m`](https://github.com/ISET/iset3d-v4/blob/dev/tutorials/materials/t_materials_properties.m) 
### The Scene
The reference scene used in this tutorial is shown in Figure 3. It is a matte sphere with 2 lights illuminating it, a distant light and an environment light. A distant light source is placed at infinity and the light from it arrives to the scene from a single direction. An environment light is an infinite light with an image map casting illumination from many, if not all, directions. In this tutorial, the image map shown in Figure 4 is used. 

<p align="center">
<img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/ref_Sphere.png" width="50%" height="50%"> <br/> 
Figure 3: Reference Scene
</p>  

<p align="center">
<img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/imageMapEx.png" width="50%" height="50%"> <br/> 
Figure 4: Image Map
</p>  

Imagine the image is pasted to the inside of a sphere. Then, each pixel's spherical coordinate is found and used to trace the light rays in the scene. More information about this can be found in the [PBRT textbook, Chapter 12](http://www.pbr-book.org/3ed-2018/Light_Sources/Infinite_Area_Lights.html). To better visualize this, a mirror sphere is placed in the scene. The mirror sphere should reflect the part of the environment behind the camera. We can flip the camera 180 degrees to see if this is accurate. Figure 5 shows (a) the mirror sphere in the scene and (b) the flipped camera view. We can spot similarities in the reflected treeline on the mirror and treeline shown after flipping the view. The code to recreate these images is in [`t_materials_properties.m`](https://github.com/ISET/iset3d/blob/dev/tutorials/materials/t_materials_properties.m). Try moving the camera perspective more to better understand the environment light.

<p align="center">
(a)<img src="https://github.com/iset/iset3d-v4/wiki/images/material/properties/mirrorALT.png" width="40%" height="40%"> 
(b)<img src="https://github.com/iset/iset3d-v4/wiki/images/material/properties/mirror_flippedALT.png" width="40%" height="40%"> <br/> 
Figure 5: (a) mirror sphere in environment light and (b) flipped camera view
</p>  


### Diffuse Material (Matte) Properties
Pure matte materials are represented by the material type 'diffuse'. These represent a purely diffuse surface meaning that all the light incident upon it is scattered at many angles. It has only 1 relevant property: the diffuse reflectivity. The diffuse reflectivity (reflectance) of a diffuse-type surface is the light that is reflected uniformly in all directions, as explained previously. 

To add roughness (sometimes called sigma), you need to use the 'coateddiffuse' material type. Reflectance plus Roughness is based off two concepts, Lambertian reflection and the Oren-Nayar Model. Lambertian reflection is when light incident on a surface is uniformly distributed in all directions. The Oren-Nayar model treats V-shaped micro-facets on a surface as each being a Lambertian reflector. The roughness value is the standard deviation of the microfacets' orientation angle. [This was true of sigma in v3, need to double check for roughness in v4].

Now understanding roughness, we can see that roughness=0 means all the microfacets on a surface have the same orientation angle. As roughness is increased, the variation of the orientation angles increases. How this affects the surface roughness is shown in Figure 6. More information about this can be found in the PBRT Textbook, Chapter 8 at these two links: [Lambertian Reflection](http://www.pbr-book.org/3ed-2018/Reflection_Models/Lambertian_Reflection.html) and [Oren-Nayar Model](http://www.pbr-book.org/3ed-2018/Reflection_Models/Microfacet_Models.html)

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/microfacets.PNG" width="50%" height="50%"> <br/> 
Figure 6: V-shaped Microfacets with varying roughness (a) high sigma value, lots of variation in orientation angle and (b) low sigma value, little variation in orientation angle.
</p>  

#### Assigning the diffuse reflectance value 2 ways
First, we change the diffuse reflectance value (sometimes referred to as kd) to reflect green light by setting the RGB values to [0 0.4 0].The result of this are shown in Figure 7a. 
```
thisR.set('material', 'white', 'reflectance', [0 0.4 0]);
```
Next, we change the diffuse reflectance value using spectral reflectance values. To do this, an empty array is created, then filled with the desired values. Lastly, the array must be transformed into a format PBRT understands using [`piMaterialCreateSPD.m`](https://github.com/ISET/iset3d/blob/dev/utilities/material/piMaterialCreateSPD.m). The results of this are shown in Figure 7b.
```
kd_val = zeros(1,length(wave));
kd_val(wave>480 & wave<600)=0.4;
spd = piMaterialCreateSPD(wave, kd_val);
thisR.set('material', 'white', 'reflectance', spd);
```
<p align="center">
a. <img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/matte_sig0.png" width="40%" height="40%"> 
b. <img src="https://github.com/isetcam/iset3d-v4/wiki/images/material/properties/matte_SpecRefVal.png" width="40%" height="40%"> <br/> 
Figure 7: Green Matte sphere using (a) RGB values and (b) Spectral Reflectance Values
</p> 

These two images look very similar but not identical. We can check this quantitatively by plotting the radiance values using the Regions of Interest technique explained previously. The plots are shown in Figure 8. The plots have a very similar shapes, with there being a slight discrepancy in the magnitude. This small difference is likely due to the way spectral power density is calculated from the RGB values. Also notice that the constant value of 0.4 is used for the reflectance of the surface in the middle wavelengths. However, the radiance of the sphere is not constant at those wavelengths. This is because the radiance is the product of the reflectance of the surface and the incident light. Therefore, the non-uniform radiance is due to the non-uniform lighting in the scene. 

<p align="center">
a. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_RGBVal.png" width="45%" height="45%"> 
b. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_SpecRefVal.png" width="45%" height="45%"> <br/> 
Figure 8: Green Matte Radiance using (a) RGB values  and (b) Spectral Reflectance Values
</p>  

#### Changing sigma 
Now, we'll change the sigma value to 100. The results are shown alongside the previous results in Figure 9. 
```
thisR.set('material', 'white', 'sigma value', 100);
```
<p align="center">
a. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matte_sig0.png" width="40%" height="40%"> 
b. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matte_sig100.png" width="40%" height="40%"> <br/> 
Figure 9: Green Matte sphere with (a) ideal reflection and (b) non-ideal reflection
</p>  

Although this may not be true for all scenes, it appears that changing sigma to 100 affected the brightness of the center region and the outer edges of the sphere. We can understand this quantitatively by comparing the average radiance values in a center region and in a fringe region of the sphere. This shown in Figure 10. In Figure 10a, with the ideal reflection shown, we can see that the center is much brighter than the fringe region with the ratio of their peaks being about 1.4. With the non-ideal reflection shown in Figure 10b, the fringe radiance remains almost the same but the center radiance decreases significantly. The ratio between center and fringe here is about 0.8. These results match up with what we can see in the two scenes.

<p align="center">
a. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_sig0.png" width="45%" height="45%"> 
b. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_sig100.png" width="45%" height="45%"> <br/> 
Figure 10: Radiance with (a) sigma=0 and (b) sigma=100
</p>  

### Uber Properties 
With a better understanding of matte properties, we now change the sphere's material to uber. Uber is not a real material, however it is a useful "kitchen sink" material that is a mixture of several materials. Because of this, it has many properties. We will focus on just three in this tutorial: diffuse reflectivity (kd), specular reflectivity (kr), and  glossy reflectivity (ks). 
 
The first thing we have to do is create the uber material and add it to our material list:
```
uberName = 'uber';
uber = piMaterialCreate(uberName, 'type', 'uber');
thisR.set('material', 'add', uber);
```
Then we can assign material to the sphere:
```
assetName = '005ID_Sphere_O';
thisR.set('asset', assetName, 'material name', uberName);
```
#### Diffuse Reflectivity
Once we have the material assigned to the sphere, we adjust the diffuse property to a blue color. This time we'll assign spectral reflectance values and convert them to PBRT's spd format. We then assign this to the kd value. The results of this are shown in Figure 11. As with the matte material, we plot the radiance values in the center and fringe regions. This is shown in Figure 12. Unsurprisingly, there is a lot of radiance coming from the short wavelengths (blue) for both regions. 

```
wave = 400:10:700;
kd_val = 0.1*ones(1,length(wave));
kd_val(wave>500)=0;
spd = piMaterialCreateSPD(wave, kd_val);
thisR.set('material', uberName, 'kd value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_1.png" width="50%" height="50%"> <br/>
Figure 11: Uber material with kd set 
</p>  

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_1.png" width="45%" height="45%"> <br/>
Figure 12: Radiance of uber sphere with only kd set 
</p>

#### Specular Reflectivity
Next we'll assign the specular reflectivity to reflect green light. Reflectance values are used again. Figure 13 shows the resulting scene.
```
kr_val = zeros(1, length(wave));
kr_val(wave>500 & wave<600) = 1;
spd = piMaterialCreateSPD(wave, kr_val);
thisR.set('material', uberName, 'kr value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_2.png" width="50%" height="50%"> <br/>
Figure 13: Radiance of uber sphere with kd & kr set 
</p>


Unsurprisingly, the biggest change we notice here is more green light being reflected off the sphere. We can also see the surrounding environment being reflected off of the sphere. Thinking back to what specular reflection is (light being reflected at a small angle with a narrow spatial distribution), we can make sense of why this happened. Addition of green light being reflected off the surface is confirmed from radiance plots in Figure 14.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_2.png" width="45%" height="45%"> <br/>
Figure 14: Radiance of uber sphere with kd & kr set 
</p>

#### Glossy Reflectivity
Next, we'll assign the glossy reflectivity to reflect red using the reflectance array method. The resulting scene is shown in Figure 15.  
```
ks_val = zeros(1, length(wave));
ks_val(wave>500 & wave<600) = 1;
spd = piMaterialCreateSPD(wave, ks_val);
thisR.set('material', uberName, 'ks value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_3.png" width="50%" height="50%"> <br/>
Figure 15: Uber material with kd, kr, & ks set
</p>

In this scene we can see a red-like spot in the center of the sphere. This brighter spot is due to the way glossy reflection works. The red light is being reflected across a wide spatial distribution making it a blurry dot. As before, we can analyze this quantitatively with radiance plots shown in Figure 16. We can now see light being reflected off the surface at all wavelengths.  

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_3.png" width="45%" height="45%"> <br/>
Figure 16: Radiance of uber sphere with only kd, kr, & ks set 
</p>


### Plastic Properties
The plastic material has two spectral properties: diffuse and glossy specular. 

After making the plastic material and setting it to the sphere like we did for the uber material, we can set the reflection properties.

#### Diffuse Reflection
We'll start with the diffuse reflection and set it using the spectral reflectance values method. We get these values from the tongue reflectivity dataset in [isetcam](https://github.com/ISET/isetcam/blob/master/data/surfaces/reflectances/tongue.mat). We start by using [`ieReadSpectra.m`](https://github.com/ISET/isetcam/blob/master/utility/file/ieReadSpectra.m) to interpolate the dataset to fit our wavelength array. The dataset contains the radiance information for 12 subjects, so we can arbitrarily decide which subset to use. Then the steps are much like before to transform it to the SPD format. The resulting scene is shown in Figure 17. 
```
tongueRefs = ieReadSpectra('tongue', wave);
thisRef = tongueRefs(:, 7);
spdRef = piMaterialCreateSPD(wave, thisRef);
thisR.set('material', plasticName, 'kd value', spdRef);
``` 
 

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plastic_1.png" width="50%" height="50%"> <br/>
Figure 17: Plastic material with kd set
</p>

We can compare the tongue reflectance with the sphere's radiance, expecting that they will be similar. However, they will not be exactly the same since radiance is the surface reflection multiplied by the lighting. Figure 18 compares the tongue data and the sphere's radiance.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/tongueRef.png" width="40%" height="40%">
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plasticRad_1.png" width="40%" height="40%"> <br/>
Figure 18: Reflectance data of (a) tongue data and (b) sphere
</p>

#### Glossy Specular Reflection
Now we'll set the specular reflection using a spectrum array.

```
ks_val = linspace(1, 0, size(wave,2));
spdRef = piMaterialCreateSPD(wave, ks_val);
thisR.set('material', plasticName, 'ks value', spdRef);
```

The scene with the glossy specularity is displayed in Figure 19. We can see some blue-ish highlights now being reflected off of the sphere.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plastic_2.png" width="50%" height="50%"> <br/>
Figure 19: Plastic material with kd set
</p> 

We can compare the plastic sphere with and without the specularilty using the radiance plots shown in Figure 20. We can see an increase in the radiance coming from the shorter wavelengths, which matches the changes in the sphere's appearance.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plasticRad_1.png" width="40%" height="40%"> 
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plasticRad_2.png" width="40%" height="40%"> <br/>
Figure 20: Plastic Radiance - kd and ks
</p> 


### Glass Properties
Lastly, we'll explore the properties of glass material. Glass has two spectral properties: transmissivity and specular reflectivity.

As before, we add in glass material to our material list and assign it to the sphere. The glass sphere with its default reflection and transmission coefficients is shown in Figure 21. These default coefficient values are both 1. This is possible because as the image is being rendered, the coefficients are normalized so that their summation conserves energy, i.e. all the incident energy is accounted for. 

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glass_1.png" width="50%" height="50%"> <br/>
Figure 21: Glass sphere with default properties
</p> 

#### Transmissivity
To understand how changing the transmission coefficient effects the image, we will set the reflection coefficient to 0 in this section.

We change the transmissivity using a spectrum array that is 0 for wavelengths 400 to 500. After 500, the coefficient for the remaining wavelengths increases linearly from 0 to 1. Then we set the reflection coefficient to 0. The resulting scene is in Figure 22. We see a reddish color which aligns with the `kt_val` array. 
```
wave = 400:10:700;
kt_val = zeros(1,length(wave));
kt_val(wave>500)=linspace(0,0.4,20);
spd = piMaterialCreateSPD(wave, kt_val);
thisR.set('material', glassName, 'kt value', spd);

kr_val = zeros(1,length(wave));
spd = piMaterialCreateSPD(wave, kr_val);
thisR.set('material', glassName, 'kr value', spd);  

```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glass_2.png" width="50%" height="50%"> <br/>
Figure 22: Glass - kt set
</p> 

#### Reflection
Now we will add in a reflection coefficient such that `kt` and `kr` sum to 1. Figure 23 shows the scene. 

```
kr_val = 1-kt_val;
spd = piMaterialCreateSPD(wave, kr_val);
thisR.set('material', glassName, 'kr value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glass_3.png" width="50%" height="50%"> <br/>
Figure 23: Glass - kt and kr
</p> 

Now we can compare the radiances of the two spheres to see how the reflection affected it quantitatively. Figure 24 shows the comparison. The radiance coming from the short and middle wavelengths has greatly increased from adding in the reflection.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_1.png" width="40%" height="40%"> 
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_2.png" width="40%" height="40%"> <br/>
Figure 24: Glass Radiance - a) only kt set b) kt and kr set
</p> 

We can also compare the radiance of the reflections on the sphere with the radiance of part of the environment it is reflecting. Following the same Regions of Interest technique, we can choose 4 regions: 1) a top section of the sphere, 2) the sky, 3) a bottom section of the sphere, and 3) the ground. We can compare the radiance of the sky with that of the top portion of the sphere and similarly for the ground and the bottom portion of the sphere. By also including the radiance of the sphere without the reflection in our plots, we can see how the reflection affects the radiance and does it match up with what it is supposed to be reflecting.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_sky.png" width="40%" height="40%"> 
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_gnd.png" width="40%" height="40%"> <br/>
Figure 24: Glass Radiance a) of sky reflections and b) of ground reflections
</p> 

