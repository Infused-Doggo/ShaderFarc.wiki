## Basic Requirements

Ensure you have the following components installed and set up before working with ShaderFarc.

 1. MMD [(MikuMikuDance)](https://learnmmd.com/downloads/) - Version 9.32 Recommended
 2. MME [(MikuMikuEffects)](https://learnmmd.com/downloads/) - Plug-in
 3. ShaderFarc [(Release)](https://github.com/Infused-Doggo/ShaderFarc/releases)

## Basic Scene Setup

Follow these steps to set up your scene for the materials:

1. **Load ShaderFarc.x:**
   - [ShaderFarc.x](https://github.com/Infused-Doggo/ShaderFarc/blob/main/-%20Add-on/ShaderFarc.x). `(Included in "- Add-on")`
   - Integrate ShaderFarc.x into your scene for post-processing used for enhancing the graphic aspect (Subsurface Scattering and Aniso).

2. **Load #ToneMap_Controller.pmx:**
   - [#ToneMap_Controller.pmx](https://github.com/Infused-Doggo/ShaderFarc/blob/main/%23ToneMap_Controller.pmx). `(Already Included)`
   - Add #ToneMap_Controller.pmx to your scene to enable post-processing features such as gamma, exposure, and saturation adjustments.

3. **Optional: Load #ShaderFarc_Controller.pmx:**
   - [#ShaderFarc_Controller.pmx](https://github.com/Infused-Doggo/ShaderFarc/blob/main/%23ShaderFarc_Controller.pmx). `(Already Included)`
   - Optionally add #ShaderFarc_Controller.pmx to your scene; it currently rotates the IBL Direction and meant to have morphs for easy shader manipulation.

## Configurations

The `"- Header"` file encompasses additional settings that allow for fine-tuning and customization of the shader behavior.

- **Enable_NPR** Set to `1` to enable Non-Photorealistic Rendering / Toon Style.

- **Eyeball_Offset** Set to `1` for improved alignment or positioning of the eyes when the UV is not fixed.

- **SSS_Intensity** This parameter likely controls the intensity of Subsurface Scattering in the shaders.

## Material

- **SHADER_TYPE** Select any of the shaders available.

- **PMX_Color** Overwrite Diffuse, Ambient, Specular (RGB) and Shininess from the PMX.

//====== General: ======//
- **Diffuse** Diffuse values.
- **Ambient** Ambient values.
- **Specular** Specular values (RGB), Reflection Intensity (W).
- **Emission** Emission values.
- **Shininess** Specular power.
- **Intensity** Diffuse values.

// - - - - - - - - - - -
- **Bump_depth**

//====== Flags: ======//
- **Normal** Enable Normal Map.
- **SpecularMap** Enable Specular Map.
- **Environment** 
- **Transparency** Enable Transparency Map.
- **Translucency** Enable TranslucencyMap.
- **OverrideIBL** Enable Environment Cubemap.

// - - - - - - - - - - -
- **NormalAlt** Enable Alternative Normal
- **Color** Enable vertex color
- **ColorAlpha** Enable vertex color alpha
- **ColorL1**Enable v_1 color
- **ColorL1Alpha** Enable v_1 color alpha
- **ColorL2** Enable v_2 color
- **ColorL2Alpha** Enable v_2 color alpha
- **ColorL3** Enable v_3 color
- **ColorL3Alpha** Enable v_3 color alpha


## Work In Progress...
---

Feel free to explore the [repository](https://github.com/Infused-Doggo/ShaderFarc) for additional information and updates.


