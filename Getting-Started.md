[latest-release]: https://github.com/docer-savior/getter-setter-postfix-idea-plugin/releases/latest

## 1. Install the plugin
### zip package installation
Download the zip package from the latest [Release][latest-release] page, then open IDEA, go to Settings --> Plugins --> Pinion --> Install Plugin from Disk
![zip](https://github.com/docer-savior/getter-setter-postfix-idea-plugin/blob/master/parts/imgs/install-plugin-from-disk.png)

### Marketplace Installation
Open IDEA, go to Settings --> Plugins, select Marketplace, enter GenerateAllSetter Postfix Completion and click Install
![Marketplace](https://github.com/docer-savior/getter-setter-postfix-idea-plugin/blob/master/parts/imgs/install-from-marketplace.png)


## 2. Open the sample project provided by me
Example project address: [docer-savior-plugin-usage-examples](https://github.com/docer-savior/docer-savior-plugin-usage-examples)

or  
```shell
git clone https://github.com/docer-savior/docer-savior-plugin-usage-examples
````
After downloading, find the `cn.gudqs.example.genset.GenerateSetterAndGetterUsage` file

## 3. Plugin usage

The base class used by the demo
````java

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
class Foo {

    private Integer testInt;

    private Long testLong;

    private Float testFloat;

    private Double testDouble;

    private Boolean testBoolean;

}
````

### generate set
````java
public void usage01() {
    // Usage 1, generate all set methods, with default values, via postfix
    Foo foo = new Foo();
    // uncomment below, cursor is behind allset, press Tab
// foo.allset
    // The following result can be obtained, and foo.allset will disappear automatically
    foo.setTestInt(0);
    foo.setTestLong(0L);
    foo.setTestFloat(0f);
    foo.setTestDouble(0D);
    foo.setTestBoolean(false);
}
````

### generate get
````java
public void usage03() {
    // Usage 3, generate all get methods, via postfix
    Foo foo = new Foo();
    // Uncomment below, cursor is behind allget, press Tab
// foo.allget
    // The following result can be obtained, and foo.allget will disappear automatically
    Integer testInt = foo.getTestInt();
    Long testLong = foo.getTestLong();
    Float testFloat = foo.getTestFloat();
    Double testDouble = foo.getTestDouble();
    Boolean testBoolean = foo.getTestBoolean();
}
````


## Lombok's @Builder quickly generates the call chain of all assignment methods

````java
public void usage04() {
    // Usage 4, generate all set methods, via builder, via postfix
    // uncomment below, cursor is behind allbuilder, press Tab
// Foo.builder().allbuilder
    // You can get the following result
    Foo foo = Foo.builder()
            .testInt(0)
            .testLong(0L)
            .testFloat(0f)
            .testDouble(0D)
            .testBoolean(false)
            .build();
}
````

## Generate all set methods according to a b.setXxx(a.getXxx()) method code with source object (a)/target object (b) to quickly implement object conversion

````java
public void usage05() {
    // Usage 5, assign the data of src to dest, which is often used to convert two different classes directly (the field names need to be the same), through postfix
    Foo src = new Foo();
    Foo dest = new Foo();
    // Uncomment below, cursor is after convert, press Tab
// dest.setTestInt(src.getTestInt());.convert
    // You can get the following result
    dest.setTestInt(src.getTestInt());
    dest.setTestLong(src.getTestLong());
    dest.setTestFloat(src.getTestFloat());
    dest.setTestDouble(src.getTestDouble());
    dest.setTestBoolean(src.getTestBoolean());
}
````