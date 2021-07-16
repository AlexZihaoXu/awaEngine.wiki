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

> **Important: **only one window can be created in awaEngine.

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

---

To change stroke weight, use `strokeWeight(w);`

```java
@Override
public void draw() {
    clear(255f, 255f, 255f, 255f);
    fill(255f, 0f, 0f, 255f);
    stroke(100f, 100f, 100f, 255f);

    // Set stroke weight to 3.
    // All outlines after this call will have a thickness of 3.
    strokeWeight(3f);

    rect(0f, 0f, 100f, 100f);
}
```



## Transforms

> **Important: ** it's highly recommended to use `pushMatrix()` to save current transformation before any transform calls, and `popMatrix()` after transforms to restore the previous status. Otherwise the drawings will transform continuously.

To move origin, use `translate(x, y);`

```java
@Override
public void draw() {
    pushMatrix(); // Save current transform status.
    clear(255f, 255f, 255f, 255f);

    // The origin will move 50 pixels right and 50 pixels down.
    translate(50, 50);

    rect(0f, 0f, 100f, 100f);
    popMatrix(); // Restore previous tranform status.
}
```

---

To rotate, use `rotate(angle);`

> **Important:** awaEngine uses <u>degrees</u> to measure angles

```java
@Override
public void draw() {
    pushMatrix(); // Save status
    clear(255f, 255f, 255f, 255f);

    // All drawings after this call will rotate 45 degrees.
    rotate(45f);

    rect(0f, 0f, 100f, 100f);
    popMatrix(); // Restore status.
}
```

---

For scaling, use `scale(x, y);`

```java
@Override
public void draw() {
    pushMatrix(); // Save status.
    clear(255f, 255f, 255f, 255f);

    // All drawings after this call will be 2 times bigger.
    scale(2f, 2f);

    rect(0f, 0f, 100f, 100f);
    popMatrix(); // Restore status.
}
```



## Handle Inputs

There are 2 types of inputs in awaEngine: Mouse and Keyboard.

**Mouse**

> To use Mouse, import `Mouse` class from `site.alex_xu.dev.frameworks.awaengine.controls.Mouse`.

- To get the position of mouse, use `Mouse.position` or `Mouse.getX()` `Mouse.getY()`.

- To check if the mouse button is pressed, use `Mouse.pressed(button)`. Normally, `0` is left, `1` is right and `2` is middle button.

---

To handle mouse event, you will have to create a `Mouse` instance, and implement those event methods you want.

```java
Mouse mouse = new Mouse() {
    @Override
    public void onMotion(float x, float y, float dx, float dy) {
        System.out.println("Mouse: " + x + ", " + y);
    }
};
```
> There are 4 types of mouse events: onPress, onRelease, onMotion, onWheel.

Then, register mouse as a event listener in `setup()` method:

```java
@Override
public void setup() {
    mouse.createListener();
}
```

 In the end, you need to destroy the listener to prevent errors:

```java
@Override
public void destroy() {
    mouse.destroyListener();
}
```

---

**Keyboard**

> To use Keyboard, import `Keyboard` class from `site.alex_xu.dev.frameworks.awaengine.controls.Keyboard`.
>
> All key indices are stored in `Keyboard.Key`

To check whether a key is pressed or not, use `Keyboard.isKeyPressed(key)`

```java
@Override
public void update() {
    if (Keyboard.isKeyPressed(Keyboard.Key.KEY_SPACE)) { // Test if space key is pressed
        System.out.println("awa");
    }
}
```

Another way to handle keyboard input is to use events.

To handle keyboard event, you will have to create a instance of `Keyboard`, and implement its method:

```java
Keyboard keyboard = new Keyboard() {
    @Override
    public void onPress(int key, boolean isRepeat, char character) {
        System.out.println(getKeyName(key) + " is pressed.");
    }

    @Override
    public void onRelease(int key) {
        System.out.println(getKeyName(key) + " is released.");
    }
};
```

And then, in `setup()` method, register this keyboard instance as a listener:

```java
@Override
public void setup() {
    keyboard.createListener(); // Create the listener.
}
```

In the end, don't forget to destroy this listener in `destroy()` method since it might cause some error:

```java
@Override
public void destroy() {
    keyboard.destroyListener(); // Destroy the listener.
}
```

To receive repeated key events, add `true` parameter when create the instance:

```java
Keyboard keyboard = new Keyboard(true){
    ...
```



