# Image Processor

*[Română](README.ro.md)*

Applies image processing filters to `.ppm` images in C++17 with no external dependencies.

## Filters

| Filter | Operation |
|---|---|
| Grayscale | `0.299*R + 0.587*G + 0.114*B` |
| Invert | `255 - value` per channel |
| Sepia | Color transformation matrix |
| Sharpen | 3x3 convolution kernel |
| Brightness | Per-pixel offset with clamping |

Filters can be chained sequentially.

## OOP Design

- `ImageFilter`: abstract base class declaring `apply()`
- Five derived filter classes implementing each operation
- `FilterPipeline`: applies multiple filters polymorphically
- `Image`: encapsulates the RGB pixel buffer and PPM I/O

## Build & Run

```bash
mkdir build
cd build
cmake ..
cmake --build .
./ImageProcessor
```

Or open and run directly in CLion.

The program prompts for:
1. Path to a `.ppm` file (or Enter to use a built-in test image)
2. List of filter numbers (e.g., `1 4` for Grayscale + Sharpen)

Saves the result to `output_filtered.ppm`.

## PPM Format

PPM is a simple plain-text RGB format (header + pixel values), chosen so it can be parsed using only the C++ STL without external libraries.

For standard images, convert `.jpg`/`.png` to PPM with IrfanView or GIMP.

## Test Files

- `test_input.ppm`: 16x16 image with 4 colored squares
- `expected_invert.ppm`: expected reference output after Invert

## Results

![Filters](screenshots/filters_comparison.png)

From left to right: Original, Grayscale, Invert, Sepia, Sharpen.
