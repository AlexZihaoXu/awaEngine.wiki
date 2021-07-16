## Adding dependencies

To add this library, just simply open `build.gradle` in your project folder, and add the following lines:

```
repositories {
    maven { 
        url 'https://jitpack.io' 
    }
}

dependencies {
    implementation 'com.github.AlexZihaoXu:awaEngine:1.0-SNAPSHOT'
    implementation 'org.lwjgl.lwjgl:lwjgl:2.9.3'
    implementation 'org.slick2d:slick2d-core:1.0.2'
    implementation 'com.github.AlexZihaoXu:LibAlexUtils:1.0-SNAPSHOT'
}
```

That's it!



## Create your first awaEngine window

To create a window, you need to import Window class from `site.alex_xu.dev.frameworks.awaengine.video`:

```java
import site.alex_xu.dev.frameworks.awaengine.video.Window;
```

And implement `setup()` `destroy()` `draw()` and `update()` methods:

```java
public class HelloWorld extends Window {
    @Override
    public void setup() {
    }

    @Override
    public void destroy() {
    }

    @Override
    public void draw() {
    }

    @Override
    public void update() {
    }
}
```

And.. that's it! Now you can launch the window in a pretty simple way like this:

```java
    public static void main(String[] args) {
        new HelloWorld().launch();
    }
```

The entire code:

```java
package your.game;

import site.alex_xu.dev.frameworks.awaengine.video.Window;

public class HelloWorld extends Window {
    @Override
    public void setup() {

    }

    @Override
    public void destroy() {

    }

    @Override
    public void draw() {

    }

    @Override
    public void update() {

    }

    public static void main(String[] args) {
        new HelloWorld().launch();
    }
}
```





## Basic drawings



## Handle Inputs

