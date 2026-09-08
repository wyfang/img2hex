# img2hex

Convert images into 4-bit grayscale hexadecimal data in your browser, then render the data as a pixel preview with adjustable colors.

[Use online](https://wangyifang.com/web/img2hex/) · [Reference project](https://github.com/robertgallup/python-bmp2hex) · [简体中文](./README.md)

![img2hex interface](https://github.com/wyfang/img2hex/assets/17900420/5272104c-75c9-4266-ab19-cafa7d74746e)

## Features

- Generate 4-bit grayscale data from a local image.
- Choose weighted, average, maximum, minimum, or desaturation conversion.
- Edit or copy hexadecimal arrays in `0x00`–`0xff` format.
- Adjust preview width, colors, and scale.

## Usage

Open `AI-help-xie-de.html` directly in your browser. The project is a single HTML page.

## Notes

Images are processed in the current browser. Each byte stores two pixels, with 4 bits per pixel.

## License

Original code is licensed under the [Apache License 2.0](./LICENSE). Images, screenshots, reference project code, and other non-original content are excluded.

See [license scope](./LICENSE_SCOPE.md) for the boundaries.
