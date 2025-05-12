# Overview

EMPV is written in C and uses openGL [glad](https://glad.dav1d.de/)/[glfw](https://www.glfw.org/) stack for window and rendering. EMPV also makes use of the [windows API](https://learn.microsoft.com/en-us/windows/win32/api/), which is why it only works on windows. Windows API tools are used for [file explorer](https://learn.microsoft.com/en-us/windows/win32/dlgbox/open-and-save-as-dialog-boxes), [TCP/IP](https://learn.microsoft.com/en-us/windows/win32/winsock/getting-started-with-winsock), and for [changing the cursor shape](https://learn.microsoft.com/en-us/windows/win32/learnwin32/setting-the-cursor-image) within the application.

# Compiling

Luckily, the repo contains everything you need to compile EMPV locally. Well, almost everything. You still need the `gcc` compiler (I've not tried MSVC or clang, but they might work). I recommend downloading and installing [w64devkit](https://github.com/skeeto/w64devkit) which not only includes `gcc` but a number of other helpful tools including GDB, Makefiles, many linux commands, and bash file support.

There are openGL libraries that are also required, but typically already exist on modern machines. EMPV uses openGL version 3.3 but only makes use of the [fixed-function pipeline](https://www.khronos.org/opengl/wiki/Fixed_Function_Pipeline) from openGL 1.x, and thus does not use textures or custom shaders. Most systems still support these legacy functions, but if they don't you might be required to install libraries as needed.

Use the command
> make win

to compile the binary, and
> make winrel

to compile with maximum optimisations turned on (for releases).

# Technologies

EMPV's rendering engine is built on a framework called turtle. This framework was developed by me (Ryan Srichai) and thus does not have much documentation. If you're familiar with [python's turtle library](https://docs.python.org/3/library/turtle.html), the openGL turtle framework works in a very similar way. The screen is drawn by moving an invisible "turtle" to different coordinates on the screen, and using the `turtlePenDown()` and `turtlePenUp()` functions to leave trails behind. OpenGL turtle also has a function `turtleRectangle()` to directly render a rectangle on the screen.

An associated library built on top of turtle is `textGL`, which allows rendering of text on the screen. The text uses a custom font that I created which includes 430 characters and can be found in the font file `fontBez.tgl`. It contains coordinates for the turtle to move to to draw each character, as well as making use of quadratic bezier curves so they look nice. Text can be rendered to the screen using the `textGLWriteString()` function.

Windows API functions from the [win32 API](https://learn.microsoft.com/en-us/windows/win32/api/) are also used. These are bundled into two headers `win32Tools.h` and `win32tcp.h` which create wrappers for windows functions (so EMPV doesn't have to touch `WCHAR` and `LPSTR` types in the main source file). The [file dialogue API](https://learn.microsoft.com/en-us/windows/win32/dlgbox/open-and-save-as-dialog-boxes) is used for saving and opening files, as is the [winsock library](https://learn.microsoft.com/en-us/windows/win32/winsock/getting-started-with-winsock) for TCP/IP.

Because EMPV only uses a small number of unchanging dependencies, it is likely to continue working for many years without requiring updates. EMPV is built from the ground up including only what is needed for the application.

# Developing EMPV

The first thing a developer might notice when editing EMPV code is that the whole project is in one massive `empv.c` file which is a couple thousand lines long. This might look intimdating but the good news is that all the functionality for the application can be found somewhere within this file. The file is organised with macros at the top, struct definitions, and then functions at the bottom. The main function is all the way at the bottom.

There is extra functionality and code stored in the header files, which in contrast to typical headers, actually contain source code. This [single-file library](https://github.com/r-lyeh/single_file_libs) approach is common in lightweight applications. The functionality for turtle, textGL, TCP/IP, and FFT is in these header files. All of them were written by me except for the FFT, which is a modified version of the [kissFFT library](https://github.com/mborgerding/kissfft).

# How it works

The main actions of EMPV are the following:
- Create applicaion window and initialise state
- Connect to AMDC
- Enter main loop (ideally 120Hz)
  - Collect data from AMDC
  - Collect interface information (mouse position, clicking status)
  - Clear the screen
  - Draw the screen

EMPV makes use of multiple threads to accomplish data collection asynchronously (so as not to slow down the rendering loop). It uses a separate [pthread](https://man7.org/linux/man-pages/man7/pthreads.7.html) for each [AMDC logging socket](https://docs.amdc.dev/getting-started/user-guide/logging/streaming.html) to allow all ethernet data to be collect "at the same time". Therefore the idea of `Collect data from AMDC` being a step in the mainloop is not completely correct. Gathering data asynchronously leaves EMPV with a number of negative side effects. Chiefly, the "most recent" sample from each socket might not be from the same moment in time, even if the variables have the same sample rate (EMPV assumes that they are) which can lead to "jitter" between different input sources (with respect to each other). Unfortunately synchronous data collection, particularly waiting on socket responses, turns out to slow down the application drastically. A better solution can certainly be achieved (possibly timestamp samples, or make use of a "signal" that performs a sample collection like the AMDS uses, maybe just collecting data more often but in smaller quantities at a time would fix this issue).

# Screen coordinates

The window is generated in the main function using the code segment

```C
    GLFWwindow* window;
    /* Initialize glfw */
    if (!glfwInit()) {
        return -1;
    }
    glfwWindowHint(GLFW_SAMPLES, 4); // MSAA (Anti-Aliasing) with 4 samples (must be done before window is created (?))

    /* Create a windowed mode window and its OpenGL context */
    const GLFWvidmode *monitorSize = glfwGetVideoMode(glfwGetPrimaryMonitor());
    int windowHeight = monitorSize -> height * 0.85;
    window = glfwCreateWindow(windowHeight * 16 / 9, windowHeight, "EMPV", NULL, NULL);
    if (!window) {
        glfwTerminate();
        return -1;
    }
    glfwMakeContextCurrent(window);
    glfwSetWindowSizeLimits(window, windowHeight * 16 / 9, windowHeight, windowHeight * 16 / 9, windowHeight);
    int width, height, oldWidth, oldHeight;
    glfwGetWindowSize(window, &oldWidth, &oldHeight);
```

The window is fixed to have a height of 85% of the monitor height, a fixed aspect ratio of `16x9`, and the window size cannot change.

the code right below determines the screen coordinates for the turtle library:

```C
/* initialize turtle */
turtleInit(window, -320, -180, 320, 180);
```

This means that the window has the following coordinate system when using turtle functions.

<img width="1630" alt="EMPVScreenCoordsEdit" src="https://github.com/user-attachments/assets/6094b2fa-6337-4ada-b1d9-2400f0a61444" />

This means using `turtleGoto(0, 0)` will put the invisible turtle in the center of the screen.

# UI elements

A number of custom UI elements have been made to support EMPV's features. These include dials, buttons, switches, and dropdowns.

Each of these UI elements have an associated `type`. The definitions of such can be found near the top of the file:

```C
typedef struct { // dial
    char label[24];
    int window;
    int type;
    int status[2];
    double size;
    double position[2]; // xOffset, yOffset
    double range[2];
    double renderNumberFactor; // divide rendered variable by this amount
    double defaultValue;
    double *variable;
} dial_t;

typedef struct { // switch
    char label[24];
    int window;
    int status;
    double size;
    double position[2]; // xOffset, yOffset
    int *variable;
} switch_t;

typedef struct {
    char inUse;
    int selectIndex;
    double color[3];
} dropdown_metadata_t;

typedef struct { // dropdown 
    list_t *options;
    char label[24];
    int index;
    int window;
    int status;
    double size;
    double position[2]; // xOffset, yOffset
    double maxXfactor;
    int *variable;
    dropdown_metadata_t metadata;
} dropdown_t;

#define BUTTON_SHAPE_RECTANGLE         0
#define BUTTON_SHAPE_ROUNDED_RECTANGLE 1
#define BUTTON_SHAPE_CIRCLE            2

typedef struct { // button
    char label[24];
    int window;
    int status;
    int shape;
    double size;
    double position[2]; // xOffset, yOffset
    int *variable;
} button_t;
```

All UI elements are bound to a "window" within EMPV using a power of two `windowID`. The base window IDs can be found at the top of the file:

```C
#define WINDOW_INFO       1
#define WINDOW_FREQ       2
#define WINDOW_EDITOR     4
#define WINDOW_ORBIT      8
#define WINDOW_OSC        32
```

Since there are up to two orbit windows, orbit windows take IDs `8` and `16`. There can be up to four oscilloscope windows taking up IDs `32`, `64`, `128`, and `256`.

Each window within EMPV has a distinct power of two windowID. The log2 of this value is the window's index in the `self.windows` array.

When constructing a UI element using `dialInit`, `switchInit`, etc. You pass in the associated window ID along with x and y offsets. The offsets are the number of coordinates from the top right of the window. Different elements have different arguments (dropdowns require a `list_t *` of strings, dials require a type `DIAL_EXP` or `DIAL_LINEAR`). UI elements also have a pointer value that is adjusted when the element is interacted with. For instance, dials use a `double *` to adjust the value of a double as the dial value is changed. Dropdowns use an `int *` to indicate the index of the selected item. Switches use an `int *` value `0` or `1` for whether the switch is toggled on. Buttons use an `int *` that is set to `1` while the button is clicked and set to `0` otherwise.

# Threads

EMPV makes use of threads for these purposes:
- Connecting to the AMDC (thread is used so the main process isn't blocked)
- Asynchronous data collecting (one thread per streamed variable)

## On-demand sockets

For performance reasons, and because the number of concurrent streams is limited, EMPV uses an on-demand system for creating and destroying sockets. Sockets are created when certain variables are requested to stream (when they are added as a source for the oscilloscope or orbit views), and are closed when they aren't needed anymore (when no oscilloscope or orbit uses them as a source). EMPV ensures that no more than four logging sockets are created by having a macro `MAX_SIMULTANEOUS_LOGGING_SOCKETS` which is set to `4`.

## Asynchronous collection

Because separate threads are used to read tcp/ip data from the AMDC, it makes the collection of this data asynchronous. It would have been smarter to sync this data by using the `timestamp` field within each tcp packet, but instead EMPV just assumes that the most recent sample from a given variable happened "right now", and that the sample received before that took place "1/`sample rate` seconds prior". This means that different variables can have some level of sync issues when compared to each other. This causes some glitches in the orbit plot and causes some phasing issues in the oscilloscope.