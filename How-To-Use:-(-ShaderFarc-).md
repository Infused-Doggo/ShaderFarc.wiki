## Basic Requirements

Ensure you have the following components installed and set up before working with ShaderFarc.

 1. MMD [(MikuMikuDance)](https://learnmmd.com/downloads/) - Version 9.32 Recommended
 2. MME [(MikuMikuEffects)](https://learnmmd.com/downloads/) - Plug-in
 3. ShaderFarc [(Release)](https://github.com/Infused-Doggo/ShaderFarc/releases)

 **Important** !!

 +. HgShadow v004 || `ShaderFarc don't make use of the traditional shadow`.

## Basic Scene Setup

Follow these steps to set up your scene for the materials:

1. **Load ShaderFarc.x:**
   - [ShaderFarc.x](https://github.com/Infused-Doggo/ShaderFarc/blob/main/-%20Add-on/ShaderFarc.x). `(Included in "- Add-on")`
   - Integrate ShaderFarc.x into your scene for post-processing used for enhancing the visuals (Subsurface Scattering and Aniso).

2. **Load #ToneMap_Controller.pmx:**
   - [#ToneMap_Controller.pmx](https://github.com/Infused-Doggo/ShaderFarc/blob/main/%23ToneMap_Controller.pmx). `(Already Included)`
   - Add it to your scene to enable post-processing features such as gamma, exposure, and saturation adjustments.

3. **Optional: Load #ShaderFarc_Controller.pmx:**
   - [#ShaderFarc_Controller.pmx](https://github.com/Infused-Doggo/ShaderFarc/blob/main/%23ShaderFarc_Controller.pmx). `(Already Included)`
   - Optional, this one can adjust the shader and change the lighting to one more accurate and advanced.

## Configurations

The `"- Settings"` file encompasses additional settings that allow for fine-tuning and customization of the shader behavior.

- **Graphic_Style** This one change the visual style from Future Tone to Megamix.

- **Toon_IBL** Set to `1` to use MM+ style instead of Arcade's NPR.

- **Eyeball_Offset** Set to `1` for improved alignment or positioning of the eyes when the UV is not fixed.

- **SSS_Intensity** This parameter likely controls the intensity of Subsurface Scattering in the shaders.


## Delay Issues with Hg_Shadow

This issue is commonly seen in the SSS, thing that I still can't find a proper solution.


1. It just takes to open MME panel and disable Hgshadow.x

![image](https://github.com/Infused-Doggo/ShaderFarc/assets/92472738/730be889-11f7-4b76-93be-5e0d005aea40)

2. Now moving to SSS_SF or DEPTH_SF, enable Hgshadow.x back

![image](https://github.com/Infused-Doggo/ShaderFarc/assets/92472738/55165129-1649-4593-9557-b1c343754304)


---

Feel free to explore the [repository](https://github.com/Infused-Doggo/ShaderFarc) for additional information and updates.


