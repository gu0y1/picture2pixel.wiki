# picture2pixel Wiki

## 目录

1. [简介](#简介)
2. [系统架构](#系统架构)
3. [模块详解](#模块详解)
   - [convert2pixel](#convert2pixel)
     - [image_processing](#image_processing)
     - [verilog_generator](#verilog_generator)
   - [convert2picture](#convert2picture)
4. [数据流与处理流程](#数据流与处理流程)
5. [核心算法](#核心算法)
   - [像素化算法](#像素化算法)
   - [图像重建算法](#图像重建算法)
6. [测试策略](#测试策略)
7. [性能优化](#性能优化)
8. [未来工作](#未来工作)

## 简介

`picture2pixel` 是一个Python库，用于将图片转换为像素化图像，并从像素数据生成图片。此库还支持生成Verilog代码以用于硬件实现。本文档详细介绍了该库的技术实现细节。

## 系统架构

系统由以下几个主要模块组成：

- `convert2pixel`: 负责将图片转换为像素数据。
  - `image_processing`: 提供图像处理的辅助功能。
  - `verilog_generator`: 生成Verilog代码。
- `convert2picture`: 负责从像素数据生成图片。

## 模块详解

### convert2pixel

#### 概述

`convert2pixel` 模块的主要功能是将输入图片转换为像素数据，并应用Floyd-Steinberg抖动算法进行处理，最终生成Verilog代码表示像素数据。

#### 主要函数

```python
def picture_to_pixel(filename, width, height, svd_r, output_dir):
    # Process the image
    image = process_image(filename, width, height, svd_r)
    
    # Apply dithering
    processed_image = apply_floyd_steinberg_dithering(image)
    
    # Generate Verilog code
    pixels = processed_image.reshape(-1, 3)
    verilog_code = generate_verilog_code(pixels)

    # Output results
    if output_dir == "0":
        print(verilog_code)
    else:
        if not os.path.exists(output_dir):
            os.makedirs(output_dir)
        base_filename = os.path.splitext(os.path.basename(filename))[0]
        output_file = os.path.join(output_dir, f"{base_filename}.p2p")
        with open(output_file, 'w') as f:
            f.write(verilog_code)
    
    return processed_image
```

#### 详细实现

1. **处理图像**:
    ```python
    image = process_image(filename, width, height, svd_r)
    ```
    - `process_image`: 该函数加载输入图像，并对其进行处理以调整到指定的宽度和高度，同时使用SVD进行降噪处理。

2. **应用Floyd-Steinberg抖动算法**:
    ```python
    processed_image = apply_floyd_steinberg_dithering(image)
    ```
    - `apply_floyd_steinberg_dithering`: 该函数对图像应用Floyd-Steinberg抖动算法，使图像在减少颜色数量的同时保持视觉效果。

3. **生成Verilog代码**:
    ```python
    pixels = processed_image.reshape(-1, 3)
    verilog_code = generate_verilog_code(pixels)
    ```
    - `generate_verilog_code`: 该函数将处理后的图像像素数据转换为Verilog代码，用于硬件实现。

4. **输出结果**:
    ```python
    if output_dir == "0":
        print(verilog_code)
    else:
        if not os.path.exists(output_dir):
            os.makedirs(output_dir)
        base_filename = os.path.splitext(os.path.basename(filename))[0]
        output_file = os.path.join(output_dir, f"{base_filename}.p2p")
        with open(output_file, 'w') as f:
            f.write(verilog_code)
    ```
    - 如果`output_dir`为"0"，则将生成的Verilog代码打印到控制台。
    - 否则，将代码保存到指定目录中的`.p2p`文件。

5. **命令行接口**:
    ```python
    if __name__ == "__main__":
        parser = argparse.ArgumentParser(description="Convert picture to pixel data.")
        parser.add_argument("filename", type=str, help="Path to the input image file")
        parser.add_argument("width", type=int, help="Width of the output pixel array")
        parser.add_argument("height", type=int, help="Height of the output pixel array")
        parser.add_argument("svd_r", type=int, help="SVD rank to use for image processing")
        parser.add_argument("output_dir", type=str, help="Directory to save the output .p2p file or '0' to print to console")

        args = parser.parse_args()

        if not os.path.isfile(args.filename) and not args.filename.startswith("http"):
            print(f"Error: The file {args.filename} does not exist.")
        else:
            picture_to_pixel(args.filename, args.width, args.height, args.svd_r, args.output_dir)
    ```
    - 使用`argparse`库解析命令行参数，以便用户在命令行界面使用此脚本。

### image_processing

#### 概述

`image_processing`模块提供了一些图像处理的辅助功能，支持主要的转换功能。

#### 主要函数

```python
def process_image(filename, width, height, svd_r):
    image = Image.open(filename)
    image = image.resize((width, height))
    image = image.convert("L")  # Convert to grayscale
    image_np = np.array(image)

    # Apply SVD for noise reduction
    u, s, vh = np.linalg.svd(image_np, full_matrices=False)
    s[svd_r:] = 0  # Zero out small singular values
    image_denoised = np.dot(u * s, vh)
    
    return image_denoised
```

#### 详细实现

1. **加载与调整大小**:
    ```python
    image = Image.open(filename)
    image = image.resize((width, height))
    ```
    - 使用`PIL`库加载并调整图像的大小。

2. **灰度转换**:
    ```python
    image = image.convert("L")
    ```
    - 将图像转换为灰度图。

3. **SVD降噪**:
    ```python
    u, s, vh = np.linalg.svd(image_np, full_matrices=False)
    s[svd_r:] = 0  # Zero out small singular values
    image_denoised = np.dot(u * s, vh)
    ```
    - 使用奇异值分解(SVD)进行图像降噪处理。

### verilog_generator

#### 概述

`verilog_generator`模块包含生成Verilog代码的功能，用于硬件实现。

#### 主要函数

```python
def generate_verilog(pixels):
    verilog_code = ""
    for idx, pixel in enumerate(pixels):
        verilog_code += f"assign pixel_{idx} = 24'h{pixel[0]:02x}{pixel[1]:02x}{pixel[2]:02x};\n"
    
    return verilog_code
```

#### 详细实现

1. **像素数据转换**:
    ```python
    for idx, pixel in enumerate(pixels):
        verilog_code += f"assign pixel_{idx} = 24'h{pixel[0]:02x}{pixel[1]:02x}{pixel[2]:02x};\n"
    ```
    - 将每个像素的数据转换为Verilog格式。

2. **生成Verilog代码**:
    ```python
    return verilog_code
    ```
    - 返回生成的Verilog代码。

### convert2picture

`convert2picture` 模块包含从像素数据生成图片的功能。

**主要函数:**
- `convert_to_picture(pixel_data: List[List[int]], output_path: str)`: 将像素数据生成图片并保存到指定路径。

**实现细节:**
- 像素数据解析
- 图像重建算法实现

## 数据流与处理流程

详细描述系统中的数据流动以及各个模块的处理流程。

## 核心算法

### 像素化算法

- 算法步骤
- 复杂度分析
- 优化策略

### 图像重建算法

- 算法步骤
- 复杂度分析
- 优化策略

## 测试策略

描述系统的测试策略，包括单元测试、集成测试以及性能测试的方法。

## 性能优化

介绍系统中性能优化的方法，包括算法优化和代码优化。

## 未来工作

列出项目的未来发展方向和计划中的改进。
