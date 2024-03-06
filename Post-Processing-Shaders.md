
# Post Processing Shaders
A post processing shader is a type of shader applied to the game's render output after the scene has been rendered, but before the final display on the screen. This allows you to modify the final image that is displayed in many ways. You can read up on minecraft shaders [here](https://docs.google.com/document/d/15TOAOVLgSNEoHGzpNlkez5cryH3hFF3awXL5Py81EMk/edit).

## Basic Post Processing Shaders
Lodestone introduces the [`PostProcessor`](https://github.com/LodestarMC/Lodestone/blob/main/src/main/java/team/lodestar/lodestone/systems/postprocess/PostProcessor.java) class, designed to facilitate the integration of post-processing shaders into Minecraft, allowing you to get started with post processing shaders within minutes.

In this guide I will walk you through creating a shader that will tint your screen pink.

### Setup
To begin, create a new class that extends Lodestone's [`PostProcessor`](https://github.com/LodestarMC/Lodestone/blob/main/src/main/java/team/lodestar/lodestone/systems/postprocess/PostProcessor.java) class, see example below.
```java
package dev.cryptic.aspect.client.shader.lodestone.post;  
  
import com.mojang.blaze3d.vertex.PoseStack;  
import net.minecraft.resources.ResourceLocation;  
import team.lodestar.lodestone.systems.postprocess.PostProcessor;  
  
public class TintPostProcessor extends PostProcessor {  
    @Override  
  public ResourceLocation getPostChainLocation() {  
        return null;  
    }  
  
    @Override  
  public void beforeProcess(PoseStack poseStack) {  
  
    }  
  
    @Override  
  public void afterProcess() {  
  
    }  
}
```
There are a few things you must do to setup this class, mainly you should modify the `getPostChainLocation()` method to return a new ResourceLocation which contains your mod's ID and the name of the shader. Next you should create a static instance of your post processor making it a singleton class.
```java
public static final TintPostProcessor INSTANCE = new TintPostProcessor();

@Override  
public ResourceLocation getPostChainLocation() {  
    return new ResourceLocation(Aspect.MOD_ID, "tint_post");
}
```
### Register Post Processor
Now you must register your new post processor using [`PostProcessorHandler`](https://github.com/LodestarMC/Lodestone/blob/main/src/main/java/team/lodestar/lodestone/systems/postprocess/PostProcessHandler.java), this will happen in the `FMLClientSetupEvent`, see example below.
```java
@Mod.EventBusSubscriber(modid = Aspect.MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)  
public class ClientModEvents  
{  
    @SubscribeEvent  
    public static void onClientSetup(FMLClientSetupEvent event) {   
        PostProcessHandler.addInstance(TintPostProcessor.INSTANCE);  
    }  
}
```
### Create your "Post" JSON file
Now your TintPostProcessor is registered! However nothing will happen just yet because we have not created the post file and program.
Remember how we had to define a ResourceLocation earlier in the method `getPostChainLocation()`?
In my example I used 
```java
new ResourceLocation(Aspect.MOD_ID, "tint_post")
```
which directly correlates with the file location `assets/aspect/shaders/post/tint_post.json` This is your "Post" JSON file and it will hold the instructions for your shader.

Below is a basic Post JSON which takes in the game's render output `minecraft:main`, hands it off to our program `aspect:tint`, and then passes it to Minecraft's `blit` program where it then **replaces** `minecraft:main`.
```json
{
	"targets": [
		"final"
	],
	"passes": [
		{
			"name": "aspect:tint",
			"intarget": "minecraft:main",
			"outtarget": "final"
		},
		{
			"name": "blit",
			"intarget": "final",
			"outtarget": "minecraft:main"
		}
	]
}
```
Now you are done with your "Post" JSON file!

### Shader Programs
When writing our "Post" JSON file it referenced something called `aspect:tint`, this is whats called a program. Essentially it is a function that we pass `minecraft:main` into before it returns the out target of `final`.
Now this is where the real magic happens.
In `assets/aspect/shaders/program/` create a new JSON file called `tint.json`
There are many values in this program file but the main ones we want to pay attention to right now are the `vertex` and `fragment` values. These specify which vertex and fragment shaders the program will use. For now keep the vertex shader as `blit`, we dont need to change that.
```json
{
    "blend": {
        "func": "add",
        "srcrgb": "srcalpha",
        "dstrgb": "1-srcalpha"
  },
    "vertex": "blit",
    "fragment": "aspect:tint",
    "attributes": [ "Position" ],
    "samplers": [
        { "name": "DiffuseSampler" }
    ],
    "uniforms": [
        { "name": "ProjMat", "type": "matrix4x4", "count": 16, "values": [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0 ] },
        { "name": "InSize", "type": "float", "count": 2,  "values": [ 1.0, 1.0 ] }
        { "name": "OutSize", "type": "float", "count": 2,  "values": [ 1.0, 1.0 ] }
    ]
}
```
Now that our program has been created we can begin creating our fragment shader (fsh)!
In the same folder as the program `tint.json`, create the fragment shader file `tint.fsh`.
```glsl
#version 150
// The game's render output
uniform sampler2D DiffuseSampler;
// The texture coordinate represented as a 2D vector (x,y)
in vec2 texCoord;
// The output color of each pixel represented as a 4D vector (r,g,b,a)
out vec4 fragColor;

void main() {
	// Extract the original color of the pixel from the DiffuseSampler
	vec4 original = texture(DiffuseSampler, texCoord);
	// Pink!
	vec3 tintColor = vec3(1.0,0.0,1.0)
	// Multiply each rgba value by the tint color.
	vec4 result = original * vec4(tintColor, 1.0);
	
	// Set the fragColor output as the result
	fragColor = result;
}
```
Now when you launch the game everything should be pink!
### Tips
If you want to be able to turn your shader on and off you can use
```java
TintPostProcessor.INSTANCE.setActive(true);
```
```java
TintPostProcessor.INSTANCE.setActive(false);
```
To toggle the shader on and off you can use the following code snippet:
```java
TintPostProcessor.INSTANCE.setActive(!TintPostProcessor.INSTANCE.isActive());
```
If you dont want the shader to be active by default you can add a static block to your `PostProcessor`
```java
public class TintPostProcessor extends PostProcessor {  
    public static final TintPostProcessor INSTANCE = new TintPostProcessor();  
    // Static block added to turn the shader off by default
    static {  
        INSTANCE.setActive(false);  
    }
    
    @Override  
	public ResourceLocation getPostChainLocation() {  
        return new ResourceLocation(Aspect.MODID, "tint");  
    }
    
    @Override  
	public void beforeProcess(PoseStack poseStack) {
	
	}
	
    @Override  
	public void afterProcess() {
	
	}
}
```

## Advanced Post Processing Shaders (WIP)
This part of the wiki is currently on hiatus until I can learn how to use [`MultiInstancePostProcessor`](https://github.com/LodestarMC/Lodestone/blob/main/src/main/java/team/lodestar/lodestone/systems/postprocess/MultiInstancePostProcessor.java) and [`DynamicShaderFxInstance`](https://github.com/LodestarMC/Lodestone/blob/main/src/main/java/team/lodestar/lodestone/systems/postprocess/DynamicShaderFxInstance.java)