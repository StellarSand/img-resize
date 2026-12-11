# img-resize

Resize images from CLI.



## Contents
- [Prerequisites](#prerequisites)
- [Supported formats](#supported-formats)
- [Installation](#installation)
- [Available options](#available-options)
- [Usage](#usage)
- [Issues](#issues)
- [Contributing](#contributing)
- [License](#license)



## Prerequisites
- [Python3](https://www.python.org/downloads/)
- [Pillow](https://pypi.org/project/Pillow/): Install using `pip install Pillow`



## Supported formats
- JPEG
- PNG
- WEBP
- TIFF
- BMP
- ICO
- ICNS
- PBM
- PGM
- PPM



## Installation
1. Clone this repo:
    ```
    git clone https://github.com/StellarSand/img-resize.git
    ```

2. Move into the project directory:
    ```
    cd img-resize
    ```

3. Give executable permissions to the script (Not required for Windows):
    ```
    chmod +x img-resize
    ```



## Available options
```
-h, --help              Show this help message and exit
-i, --input             Input image file
-o, --output            Output filename without extension
-s, --size              Output size in px (default = 600 600)
-q, --quality           JPEG quality from 1 to 100 (default = 100)
```



## Usage
- Resize an image with default values:
    ```
    python3 img-resize -i <input_filename>
    ```
    **Example**:
    ```
    python3 img-resize -i cover.png
    ```
    ```
    python3 img-resize -i /home/user/Downloads/icon.jpg
    ```

- Resize an image to a custom size:
    ```
    python3 img-resize -i <input_filename> -s <width height>
    ```
    **Example**:
    ```
    python3 img-resize -i /home/user/Downloads/icon.jpg -s 500 500
    ```

- Resize a JPEG image and change the quality (1 to 100):
    ```
    python3 img-resize -i <input_filename> -s <width height> -q <quality>
    ```
    **Example**:
    ```
    python3 img-resize -i icon.jpg -s 500 500 -q 80
    ```



## Issues
If you find bugs or have suggestions, please report it to the [issue tracker](https://github.com/StellarSand/img-resize/issues). 
- Please search for existing issues before opening a new one. Any duplicates will be closed.



## Contributing
Pull requests can be submitted [here](https://github.com/StellarSand/img-resize/pulls).



## License
This project is licensed under the terms of [GPL v3.0 license](https://github.com/StellarSand/img-resize/blob/main/LICENSE).
