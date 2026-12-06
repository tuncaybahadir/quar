# Changelog

All notable changes to `quar` will be documented in this file

## 1.10.0 - 2026-12-07

### What's Changed

* A pixelsPerModule() method has been added to the Generate class as an alternative to size(). The size is calculated when generate() is called, from the module count of the text, so the QR code is always displayed crisp regardless of the order of the margin(), errorCorrection(), encoding() and version() calls (PR #9 by @jezmck).
* PHP 8.6 support has been added.
* README file has been updated.

## 1.9.0 - 2026-10-24

### What's Changed

* A getVersion() method has been added to the Generate class, returning the QR code version (1-40) that will be generated for a given text, without rendering it (issue #6).
* A getModuleCount() method has been added to the Generate class, returning the number of modules per side (including the margin), so the QR code can be sized to an exact multiple and displayed crisp instead of blurry.
* laravel/pint package version updated to 1.30
* README file has been updated.

## 1.8.1 - 2026-06-13

### What's Changed

* README file has been updated.

## 1.8.0 - 2026-06-13

### What's Changed

* A version() method has been added to the Generate class, allowing a specific QR code version (1-40) to be forced. When it is not used, the version is still selected automatically as before.
* VERSION_1 through VERSION_40 constants have been added to the Quar facade for readable version selection.
* README file has been updated.

## 1.7.4 - 2026-06-13

### What's Changed

* PNG QR codes are now rendered as SVG first and then rasterized with Imagick, fixing the "non-conforming drawing primitive definition `push'" error thrown by ImageMagick 7.x when generating PNGs with gradients (issue #8).
* Gradient support for PNG generation has been preserved instead of falling back to the GD renderer.

## 1.7.3 - 2026-03-29

### What's Changed

* Support for Laravel 13 has been confirmed.
* laravel/pint package version updated to 1.29
* README file has been updated.

## 1.7.0 - 2025-11-27

### What's Changed

* PHP 8.2 and 8.5 support has been added. The minimum PHP version has been updated to 8.2.
* laravel/pint package version updated to 1.26
* README file has been updated.

## 1.6.2 - 2025-11-15

### What's Changed

* An error checking structure has been added for the file_get_contents method within the merge method of the Generate class.
* README file has been updated.

## 1.6.1 - 2025-11-10

### What's Changed

* README file has been updated.

## 1.6.0 - 2025-11-10

### What's Changed

* New methods have been added to the Generate.php class for writing text to QR codes, and checks for text operations have been implemented within the generate method.
* The TextOverlay class has been prepared for writing text around the QR code.
* laravel/pint package version updated to 1.25
* README file has been updated.

## 1.5.4 - 2025-07-24

### What's Changed

* laravel/pint package version updated to 1.24

## 1.5.3 - 2025-07-02

### What's Changed

* Conditionable trait belonging to Laravel was included in the Generate.php class.
* README file has been updated.

## 1.5.2 - 2025-06-03

### What's Changed

* In Generate.php, the value of the $encoding variable has been edited to be fetched from the Encoder class.
* README file has been updated.

## 1.5.1 - 2025-05-29

### What's Changed

* Working tests were performed with Laravel 10, Php 8.3 and Php 8.4 versions.
* Some document images have been renamed.
* README file has been updated.

## 1.5.0 - 2025-05-24

### What's Changed

* Two body pattern designs were included in the project.
* Body pattern images have been replaced with larger images.
* README file has been updated.

## 1.4.1 - 2025-05-15

### What's Changed

* Fixed a bug where assigning a style value while creating a QR Code would change the marker design.
* README file has been updated.

## 1.4.0 - 2025-05-13

### What's Changed

* Added New Marker Type Called Ring.
* README file has been updated.

## 1.3.2 - 2025-05-11

### What's Changed

* The incorrect type definition of $errorCorrection in the Generate class has been edited and phpdocs has been updated.

## 1.3.1 - 2025-05-10

### What's Changed

* README file has been updated.

## 1.3.0 - 2025-05-10

### What's Changed

* Merge method base_path usage has been fixed.
* For the use of hex colors, the hexToRgb method is included in the Generate class as private.
* color, backgroundColor methods have been adapted to use hex color codes.
* Added eyeColorFromHex method for using hex color codes in eye color paintings.
* createColor method has been converted to private method.
* hex color code usage and background coloring examples have been added.
* laravel/pint package version updated to 1.22.1
* README file has been updated.

## 1.2.4 - 2025-05-02

### What's Changed
* Examples for the body pattern have been added to the readme file and the file has been made more readable.
* Updated composer.json file description field.

## 1.2.3 - 2025-04-28

### What's Changed
* Sample scripts and result screens for the merge operation have been added to the README file.

## 1.2.2 - 2025-04-28

### What's Changed

* The createImage, setProperties, calculateCenter, calculateOverlap methods in the ImageMerge class have been made private.
* Fixed the transparent image background issue in the ImageMerge class merge method and made performance improvements specific to php 8.3 and 8.4.


## 1.2.1 - 2025-04-27

### What's Changed

* Fixed an error when triggering the merge method.

## 1.2.0 - 2025-04-26

### What's Changed

* Removed version information from composer.json.
* The missing return types and docs parts of the methods in the classes have been edited.
* Fixed data control has been added for type in the Generate class gradient method.
* README file has been updated.

## 1.0.0 - 2025-04-10

### What's Changed

* Version structure has been changed.
* laravel/pint package version updated to 1.22.
* README file has been updated.