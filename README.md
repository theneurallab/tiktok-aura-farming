# ASCII Video Player

This project transforms regular video files into text-based animations using ASCII characters, creating a unique retro-style viewing experience.

## Preview

Here are some screenshots of the ASCII Video Player in action:

![ASCII Video Player Screenshot 1](data/images/shot.png)

![ASCII Video Player Screenshot 2](data/images/shot1.png)

## Features

- **Video to ASCII Conversion**: Converts video frames to ASCII art in real-time
- **Frame Interpolation**: Uses frame interpolation for smoother playback
- **Terminal Playback**: Displays ASCII video directly in your terminal
- **Cross-Platform Support**: Works on Windows, macOS, and Linux
- **Customizable Output**: Adjustable width and playback duration

## Requirements

- Python 3.6+
- OpenCV (opencv-python)
- Pillow (PIL)

## Installation

1. Fork this repository: `https://github.com/theneurallab/tiktok-aura-farming.git`

2. Clone your forked repository (replace `YOUR_USERNAME` with your actual GitHub username):

```bash
git clone https://github.com/YOUR_USERNAME/tiktok-aura-farming.git
cd tiktok-aura-farming
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the code using the following command:

```bash
python main.py
```

### Controls

- Press `Ctrl+C` to stop playback at any time

## Project Structure

```
tiktok-aura-farming/
├── main.py                # Main script
├── requirements.txt       # Project dependencies
├── data/
│   ├── images/
│   │   ├── shot.png       # Preview screenshot 1
│   │   └── shot1.png      # Preview screenshot 2
│   └── video/
│       └── video.mp4      # Video file
```

## Technical Details

### ASCII Conversion

The conversion from image to ASCII uses a character set from light to dark:

```
"    :;;##"
```

Each pixel's brightness determines which character is used, creating a text representation of the image.

### Frame Interpolation

To achieve smoother playback, the player can generate intermediate frames between actual video frames. This is controlled by the `interpolation_factor` parameter, with higher values creating more intermediate frames.

## Limitations

- Terminal size affects the quality of the ASCII art
- Performance depends on your system's capabilities
- Very fast-moving scenes may appear blurry in ASCII

Made with ❤️ by [Neural Lab](https://www.theneurallab.com/) 