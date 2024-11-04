Spectrum Analyzer using HTML, CSS, and JavaScript

This project is a web-based audio spectrum analyzer built using the Web Audio API. It visualizes real-time audio input, allowing users to view frequency bars of the input from their device's microphone.

Table of Contents
[Getting Started](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#getting-started)
[How It Works](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#how-it-works)
[Code Overview](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#code-overview)
[Troubleshooting](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#troubleshooting)
[Mobile Support](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#mobile-support)
[License](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/Spectrum-Analyzer-Wiki-Page/_edit#license)

Getting Started
Clone or Download the Repository

Clone the repository or download it as a ZIP file.
Extract the files to your preferred location.
Run the Project

Open the index.html file in a compatible web browser, such as Chrome.
When prompted, click the "Start Spectrum Analyzer" button to grant microphone access and start the analyzer.
Required Permissions

The analyzer requires access to the microphone. Ensure you allow microphone permissions when prompted.
How It Works
The Spectrum Analyzer uses the Web Audio API to visualize frequency data from real-time audio input. Here’s a breakdown of the process:

AudioContext & AnalyserNode Setup

An AudioContext object is created to manage audio playback.
The AnalyserNode provides real-time frequency data, which is processed to display the spectrum.
Frequency Data Processing

The AnalyserNode's getByteFrequencyData method retrieves the frequency data as an array.
This data is visualized by rendering bars on a canvas, where each bar height corresponds to the frequency amplitude.
Visualization

The spectrum is displayed in a <canvas> element using JavaScript and HTML5 Canvas API for animation.
Code Overview
HTML Structure

A simple structure with an header, a canvas element for visualization, and a button to start the analyzer.


Center-aligns the elements and provides a border around the canvas.
css

JavaScript Code

Initializes AudioContext, sets up AnalyserNode, requests microphone access, and animates the frequency data on the canvas.

Troubleshooting
"AudioContext was not allowed to start" Error

This issue often occurs because mobile browsers require user interaction to start AudioContext. The Start Spectrum Analyzer button ensures user gesture compliance to prevent this error.
Button Display Issues on Mobile

If two buttons appear, ensure only one instance of the button is created. The code includes a check to avoid duplicate buttons.
Microphone Permissions

Ensure that the browser has permission to use the microphone. Check settings if permission is denied.
No Visualization

Verify that the draw() function is being called, and confirm the microphone is picking up sound. Connect the device to chrome://inspect to view console logs for errors.
Mobile Support
Mobile compatibility is handled by adding touch event listeners. Please ensure your browser is updated to support Web Audio API features. Some mobile browsers may need to enable microphone permissions manually.

Note: Testing on Chrome for Android generally yields the best results for this project.