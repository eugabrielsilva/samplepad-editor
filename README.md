# SamplePad Kit Editor

## Getting SamplePad Kit Editor

SamplePad Kit Editor releases are available on the GitHub [releases page](https://github.com/eugabrielsilva/samplepad-editor/releases).

## Overview

SamplePad Kit Editor is an application that allows you to create and edit custom drum kits for the [Alesis SamplePad Pro](https://www.alesis.com/products/view2/samplepad-pro) or [Alesis SampleRack](https://www.alesis.com/products/view2/samplerack) directly on macOS, Windows, or Linux. It uses an intuitive drag-and-drop interface to quickly and easily create custom drum kits. All pad parameters are available to edit, and it is significantly easier than navigating all the details on the SamplePad itself.

<img src="docs/SamplePad%20Kit%20Editor%20v6.png" alt="SamplePad Kit Editor v0.6 screenshot" width="400">

## How to use SamplePad Kit Editor

### Getting Started

1. Open SamplePad Kit Editor
1. Insert your SamplePad SD card into your computer
1. Select your device type (SamplePad Pro or SampleRack) from the Edit menu
1. Click the "Load SD Card" button (or select "Load SD Card" in the Edit menu) and select the root directory of the SD card

This loads any existing samples and kits on the SD card for you to edit. It is generally best to start with a blank SD card, as that allows for better filename organization (see "Importing Samples" below).

### Importing Samples

Imported samples are automatically formatted as 16-bit, 44.1 kHz, 8-character WAV files. After importing samples through SamplePad Kit Editor, you will still see the original file name (when it is longer than 8 characters), allowing for better, more intuitive sample organization.

1. Click import samples at the bottom of the sample section
1. Select one or more .wav files, or a directory
1. If a directory is selected, all WAV files within it and its subdirectories will be imported

### Editing a Kit

1. Select a kit from the dropdown to edit an existing kit. You can also import a kit from an existing `.kit` file that is not on the SD card, or create a kit from scratch
1. Search through samples on the left and drag them onto an individual pad to set that pad's sample
1. Tweak pad parameters by clicking, holding, and dragging a knob up or down to adjust its value
1. Change mute groups by selecting one of 16 possible groups
1. Access Layer B sample and velocity parameters by clicking on the dropdown icon on the right

Once you're satisfied, save your kit. Saving it as a new kit will create a new `.kit` file and not affect the original. Put it into your SamplePad and try it out!

### MIDI Control

While creating or editing a kit, you can test it by connecting a MIDI controller to your computer. Once connected, select a device through `Edit > MIDI Settings` (or `Scan for MIDI Devices` if it does not appear). Playing MIDI notes on the selected device shows which pad is being played and triggers the sample attached to it. Triggers are velocity-dependent, and Layer B is supported.

## Helping Out

### Testing

Testing has primarily been performed with a SamplePad Pro, so compatibility with other models or firmware versions may vary. If you use a SamplePad, SamplePad Pro, or SampleRack, please report any issues you encounter. Make sure to back up your SD card before testing.

Please also report successful tests. You can open an issue on the project's [GitHub page](https://github.com/eugabrielsilva/samplepad-editor/issues).

### Compiling

Want to build the app yourself?

Install Node.js and npm, then run:

```sh
git clone https://github.com/eugabrielsilva/samplepad-editor.git
cd samplepad-editor
npm install
npm run dev
```

Create a production build with `npm run build`. Platform packages can be created with `npm run pack` (macOS), `npm run pack:win`, `npm run pack:linux`, or `npm run pack:all`.
