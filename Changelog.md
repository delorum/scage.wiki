### Version 0.9

* new api: controls deletion api, pausable and non-pausable controls [e1df86d969](https://github.com/dunnololda/scage/commit/e1df86d969eca456b6fbaee9caa9a35417d659c8), [3868648d44](https://github.com/dunnololda/scage/commit/3868648d4428944a3ebfb416c6b643b235da810d), [ea556b1107](https://github.com/dunnololda/scage/commit/ea556b110703bdabdf5f9f39bbfd6cd93d318a60)
* new api: value, valueOrDefault() in State [a96e6b27ed](https://github.com/dunnololda/scage/commit/a96e6b27ed7b873e3d32e52e8d076e288d40c904), [0730402fcc](https://github.com/dunnololda/scage/commit/0730402fcc5a9407dbe0253641932c1e93ad0f4a)
* new api: drawTraceLocation() in RenderLib, [6d95f1b5e3](https://github.com/dunnololda/scage/commit/6d95f1b5e30b8f2cc060cfb6bbcd9a7ba438b09c)
* added offline check separate from ping in net api. ping is not required anymore [0730402fcc](https://github.com/dunnololda/scage/commit/0730402fcc5a9407dbe0253641932c1e93ad0f4a), [17497357f3](https://github.com/dunnololda/scage/commit/17497357f30c0910f91505548b7e0f047b11cbeb), [e5a8747d87](https://github.com/dunnololda/scage/commit/e5a8747d87e9254591249b540db831b79d4c2638)
* windowSize, title, windowWidth, windowHeight have setters now. You can use them like this: windowSize = (800, 600) [3d36364f58](https://github.com/dunnololda/scage/commit/3d36364f58bd06a590802fcd3fe4a13736c38a19), [aba8ff968e](https://github.com/dunnololda/scage/commit/aba8ff968e1611c545298c6506f17600337c9ee1)
* fixed MultiController to work properly [f185c88ba5](https://github.com/dunnololda/scage/commit/f185c88ba5c4b79070abf0272c51f525c42dba4a)
* fixed app centering on startup [58e55d13cd](https://github.com/dunnololda/scage/commit/58e55d13cd4344ffc1d28d15a483ee970b9351fd)
* lang have setter: you can change the app language as simple as typing: lang = "ru" [fec5dfd033](https://github.com/dunnololda/scage/commit/fec5dfd03344f5a8bbcacce52fb6f36034fbc4d1)
* added multiple property files support: you can specify several files via -Dscage.properties=... [c583b98d44](https://github.com/dunnololda/scage/commit/c583b98d447f702adcd83b7fde57c346d1a97595)
* new api: app_version which retrieves the program vesrion from pom.xml [c583b98d44](https://github.com/dunnololda/scage/commit/c583b98d447f702adcd83b7fde57c346d1a97595)
* fixed StaticPolygon to make it possible to move by coord changing [a1ebce3589](https://github.com/dunnololda/scage/commit/a1ebce3589f2ddfc79eba463f7baac4c42b84875)
* updated events framework to make it possible to pass arguments for event [e078b869cd](https://github.com/dunnololda/scage/commit/e078b869cd8008800a0b8a5b915fd2ee0e62601e)
* also other fixes and improvements in all engine's frameworks