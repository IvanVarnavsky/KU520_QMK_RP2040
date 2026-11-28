# viewsonic_ku520

![viewsonic_ku520](https://habrastorage.org/r/w1560/getpro/habr/upload_files/958/fa5/90b/958fa590bd8ca909c9dba0fa701789b0.jpg)

*A short description of the keyboard/project*

* Keyboard Maintainer: [Ivan Varnavsky](https://github.com/IvanVarnavsky)
* Hardware Supported: *The PCBs, controllers supported*
* Hardware Availability: *Links to where you can find this hardware*

Make example for this keyboard (after setting up your build environment):

    make viewsonic_ku520:default

Flashing example for this keyboard:

    make viewsonic_ku520:default:flash

To see details regarding the repair of the ViewSonic KU520 keyboard, please visit the [habr.com](https://habr.com/ru/articles/857914). See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 3 ways:

* **Bootmagic reset**: Hold down the key at (0,0) in the matrix (usually the top left key or Escape) and plug in the keyboard
* **Physical reset button**: Briefly press the button on the back of the PCB - some may have pads you must short instead
* **Keycode in layout**: Press the key mapped to `QK_BOOT` if it is available
