![](https://www.comp.nus.edu.sg/~guoyi/project/picture2pixel/img/title.png)

Welcome to the online tutorial for the Picture2Pixel project. This tutorial will guide you from installing dependencies to completing an exciting FPGA project. It is recommended to watch the video tutorial [video tutorial](https://comp.nus.edu.sg/~guoyi/project/picture2pixel/video/p2p_tutorial.mp4), and then use this online tutorial to implement your FPGA development with Picture2Pixel.

# Stage 1: Install Dependencies
## Installing Python

Before using the Picture2Pixel library, we need to install Python on your Windows 10 system. Here are the detailed installation steps:

1. **Download Python installer**:
   - Open your browser and visit the [official Python website](https://www.python.org/).
   - Click on the “Downloads” tab and select “Windows”.
   - Find the latest version of Python on the page (there is usually a recommended version) and click the download button.

2. **Run the installer**:
   - After the download is complete, double-click the downloaded installer.
   - In the installer welcome screen, check the “Add Python to PATH” option (this is very important to ensure you can use Python directly from the command line).
   - Click the “Customize installation” button.

3. **Customize installation options**:
   - On the Optional Features page, make sure all options are selected (such as pip, tcl/tk, Python test suite, etc.), then click “Next”.
   - On the Advanced Options page, it is recommended to check “Install for all users” and “Precompile standard library”, then click “Install” to begin the installation.

4. **Complete the installation**:
   - Wait for the installer to complete all the steps. Once successful, you will see the message “Setup was successful”.
   - Click “Close” to close the installer.

5. **Verify the installation**:
   - Open the command prompt (press `Win + R`, type `cmd`, and press Enter).
   - Type `python --version` in the command prompt. If you see something like `Python 3.x.x`, it means Python is installed correctly.
   - You can also type `pip --version` to confirm the installation of pip (the Python package manager).

At this point, Python is successfully installed on your Windows 10 system. Next, you can follow the steps in the online tutorial to learn how to use the Picture2Pixel library to create your FPGA project. It is recommended that you watch the video tutorial (5 minutes and 25 seconds) before reading the online tutorial to better understand the process.

## Installing pip

If you don't have pip installed on your system, follow these steps to install pip:

1. **Download get-pip.py**:
   - Open your browser and go to the [pip installation script page](https://bootstrap.pypa.io/get-pip.py).
   - Right-click on the page and select "Save As..." to download the `get-pip.py` file to your computer.

2. **Run get-pip.py**:
   - Open the command prompt (press `Win + R`, type `cmd`, and press Enter).
   - Navigate to the directory where you downloaded the `get-pip.py` file. For example, if you saved it to your Downloads folder, you would type:

```
cd %HOMEPATH%\Downloads
```

- Run the script by typing the following command and pressing Enter:

```
python get-pip.py
```


3. **Verify the installation**:
- After the script completes, verify that pip is installed by typing the following command in the command prompt:

```
pip --version
```

- This command should display the version of pip that was installed, confirming that pip is now available on your system.

With pip installed, you can now proceed to install the Picture2Pixel package or any other Python packages you need.


## Installing Picture2pixel Python Library

To use the Picture2Pixel library, you first need to install the package. Follow these steps to install Picture2Pixel using pip:

1. **Open Command Prompt**:
   - Press `Win + R`, type `cmd`, and press Enter to open the command prompt.

2. **Install Picture2Pixel package**:
   - In the command prompt, type the following command and press Enter:
   
```
pip install picture2pixel
```


3. **Verify the installation**:
- After the installation is complete, you can verify that Picture2Pixel has been installed correctly by typing the following command in the command prompt:

```
pip show picture2pixel
```

- This command will display information about the Picture2Pixel package if it has been installed correctly.

Now that you have installed the Picture2Pixel package, you are ready to start using it to create your FPGA projects. Continue following the tutorial for detailed instructions on how to use Picture2Pixel.

