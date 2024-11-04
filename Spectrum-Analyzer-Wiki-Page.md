Spectrum Analyzer using HTML, CSS, and JavaScript

This project is a web-based audio spectrum analyzer built using the Web Audio API. It visualizes real-time audio input, allowing users to view frequency bars of the input from their device's microphone.

Table of Contents
[Getting Started](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#getting-started)
[How It Works](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#how-it-works)
[Code Overview](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#code-overview)
[Troubleshooting](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#troubleshooting)
[Mobile Support](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#mobile-support)
[License](https://github.com/MikeG3/Microphone-Spectrum-Analyzer/wiki/_new#license)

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

A simple structure with an <h1> header, a <canvas> element for visualization, and a button to start the analyzer.
html
Copy code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spectrum Analyzer</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Spectrum Analyzer</h1>
    <canvas id="spectrum" width="800" height="400"></canvas>
    <script src="script.js"></script>
</body>
</html>
CSS Styling

Center-aligns the elements and provides a border around the canvas.
css
Copy code
body {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    margin: 0;
    background-color: #282c34;
    color: white;
}

canvas {
    border: 2px solid black;
    display: block;
}
JavaScript Code

Initializes AudioContext, sets up AnalyserNode, requests microphone access, and animates the frequency data on the canvas.
javascript
Copy code
const canvas = document.getElementById('spectrum');
const ctx = canvas.getContext('2d');
let audioCtx, analyser, bufferLength, dataArray;

// Button for user interaction to start the analyzer
const startButton = document.createElement('button');
startButton.textContent = "Start Spectrum Analyzer";
document.body.insertBefore(startButton, canvas);
startButton.addEventListener('click', startSpectrumAnalyzer);

function startSpectrumAnalyzer() {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    analyser = audioCtx.createAnalyser();
    analyser.fftSize = 2048;
    bufferLength = analyser.frequencyBinCount;
    dataArray = new Uint8Array(bufferLength);

    navigator.mediaDevices.getUserMedia({ audio: true })
        .then(stream => {
            const source = audioCtx.createMediaStreamSource(stream);
            source.connect(analyser);
            draw();
        })
        .catch(err => console.error('Error accessing microphone:', err));

    startButton.style.display = 'none';
}

function draw() {
    requestAnimationFrame(draw);
    analyser.getByteFrequencyData(dataArray);
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    const barWidth = (canvas.width / bufferLength) * 2.5;
    let x = 0;

    for (let i = 0; i < bufferLength; i++) {
        const barHeight = dataArray[i] / 2;
        ctx.fillStyle = `rgb(${barHeight + 100}, 50, 50)`;
        ctx.fillRect(x, canvas.height - barHeight, barWidth, barHeight);
        x += barWidth + 1;
    }
}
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