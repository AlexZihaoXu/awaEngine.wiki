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

The complete code:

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

**Everything related to draw should be done in `draw()` function**

To clear the screen, use `clear(r, g, b, a);`

```java
@Override
public void draw() {
    // This will clear the entire screen with white color. 
    clear(255f, 255f, 255f, 255f); 
}
```
---

To draw a rectangle, just simply use `rect(x, y, w, h);`

```java
@Override
public void draw() {
    clear(255f, 255f, 255f, 255f);
    
    // This will draw a 100x100 rectangle to the top-left of the screen.
    rect(0f, 0f, 100f, 100f);
}
```
There are also some other shapes available, such as:

- `circle(x, y, radius, pointCount);`
- `polygon(float[] poses);`
- ...

---

To change the fill color, use `fill(r, g, b, a);`

```java
@Override
public void draw() {
    clear(255f, 255f, 255f, 255f);
    
    // Set the filling color to red.
    // All the draw actions later will use this color to fill shapes
    fill(255f, 0f, 0f, 255f);
    
    rect(0f, 0f, 100f, 100f);
}
```

---

For stroke color, use `stroke(r, g, b, a);`

```java
@Override
public void draw() {
    clear(255f, 255f, 255f, 255f);
    fill(255f, 0f, 0f, 255f);
    
    // Set stroke color to grey.
    // All outline colors after this call will become grey.
    stroke(100f, 100f, 100f, 255f);
    
    rect(0f, 0f, 100f, 100f);
}
```



## Transforms



## Handle Inputs

