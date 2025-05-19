# The Datadriven Registry System
## Added in 0.0.1-Alpha
The Datadriven Registry System allows for easily adding Datadriven Registries, you just need to Specify a Serializer and a Type,
Example

ExampleDatadrivenRegistry.java
```java
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.IHaveASerializerAndType;
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.ISerializer;
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.IType;

public class ExampleDatadrivenRegistry implements IHaveASerializerAndType<ExampleDatadrivenRegistry> {
    // making a Simple Name Field
    private final String name;

    public ExampleDatadrivenRegistry(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    @Override
    public ISerializer<ExampleDatadrivenRegistry> getSerializer() {
        // Returning the Global Serializer Instance
        return ExampleSerializer.INSTANCE;
    }

    @Override
    public IType<ExampleDatadrivenRegistry> getType() {
        // Returning the Global Type Instance
        return ExampleType.INSTANCE;
    }
}
```

ExampleType.java
```java
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.ISerializer;
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.IType;

public class ExampleType implements IType<ExampleDatadrivenRegistry> {
    public static final ExampleType INSTANCE = new ExampleType();
    @Override
    public ISerializer<ExampleDatadrivenRegistry> getSerializer() {
        return ExampleSerializer.INSTANCE;
    }

    @Override
    public boolean shouldSendToClient() {
        // Return True if you want your Registry to be sent to the Client, if false you can leave the methods With PacketByteBufs in the Serializer empty
        return false;
    }
}
```

ExampleSerializer.java

```java
import com.google.gson.JsonElement;
import com.google.gson.JsonObject;
import net.minecraft.network.PacketByteBuf;
import net.villagerzock.projektarbeit.registry.dataDrivenRegistry.ISerializer;

public class ExampleSerializer implements ISerializer<ExampleDatadrivenRegistry> {
    public static final ExampleSerializer INSTANCE = new ExampleSerializer();
    @Override
    public void write(ExampleDatadrivenRegistry object, PacketByteBuf byteBuf) {
        // Writing a String into the ByteBuf
        byteBuf.writeString(object.getName());
    }

    @Override
    public ExampleDatadrivenRegistry read(JsonElement jsonElement) {
        // Making a JsonObject from the JspnElement, this can also be a JsonArray, it just specifies the Base Type of the File
        JsonObject jsonObject = jsonElement.getAsJsonObject();
        // Reading the Name from the JsonObject and constructing an ExampleDatadrivenRegistry Object out of it
        return new ExampleDatadrivenRegistry(jsonObject.get("name").getAsString());
    }

    @Override
    public ExampleDatadrivenRegistry read(PacketByteBuf packetByteBuf) {
        // Reading the Name from the ByteBuf and constructing an ExampleDatadrivenRegistry Object out of it
        return new ExampleDatadrivenRegistry(packetByteBuf.readString());
    }
}
```

> For further inspection these Classes can be found at [net.villagerzock.projektarbeit.example](https://github.com/Villagerzock/ZeldaMod/tree/master/src/main/java/net/villagerzock/projektarbeit/example)



