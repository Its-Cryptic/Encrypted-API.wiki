To begin with using .obj models inside of a renderer you first must register a custom model.

Create a model file that extends ObjModel
```java
public class IcoSphereModel extends ObjeeectModel {
    public static IcoSphereModel INSTANCE = new IcoSphereModel();

    @Override
    public ResourceLocation getModelLocation() {
        return new ResourceLocation("modid", "ico_sphere");
    }
}
```
Place the ico_sphere.obj file in `assets/modid/obj/ico_sphere.obj`

Now you must register your model class by placing the model in the constructor.
Heres an example:
```java
    public Aspect() {
        ObjModelRegistry.registerModel(MonkeyModel.INSTANCE);
    }
```

Now you can use the model in any renderer by calling 
```java
IcoSphere.INSTANCE.renderModel(poseStack, vertexConsumer);
```

You can also render faces individually by using
```java
IcoSphere.INSTANCE.faces.forEach(face -> {
     face.renderTriangle(poseStack, vertexConsumer, packedLight);
})
