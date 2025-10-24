# puck.erUp

A web-based Eddystone beacon controller for Puck.js devices. Configure your Puck.js to broadcast URLs via Bluetooth Low Energy (BLE) with visual LED feedback.

## Features

- Configure Puck.js as an Eddystone URL beacon
- Broadcast shortened URLs via BLE
- Blue LED (LED1) flashes continuously while beacon is active
- Start/stop beacon control from web interface
- Modern, responsive web UI

## Usage

1. Open `test.html` in a web browser
2. Shorten your target URL (https://aformulationoftruth.com) using:
   - [TinyURL](https://tinyurl.com)
   - [Bitly](https://bitly.com)
   - Or any other URL shortener
3. Paste the shortened URL into the input field
4. Click "Start Beacon" to configure your Puck.js
5. The blue LED will flash every 500ms while broadcasting
6. Click "Stop Beacon" to stop advertising and turn off LEDs

## Technical Details

### Eddystone Beacon
The Puck.js broadcasts an Eddystone-URL beacon using the `ble_eddystone` module. The beacon interval is set to 100ms for optimal discoverability.

### LED Behavior
- **LED1 (Blue)**: Flashes at 500ms intervals while beacon is active
- **LED2 (Red)**: Quick double-blink confirmation when beacon starts
- All LEDs turn off when beacon stops

### URL Length Limitations
Eddystone-URL beacons have limited space (~18 bytes for the URL). Always use a URL shortener to ensure compatibility.

## Requirements

- Puck.js device
- Web browser with Web Bluetooth support (Chrome, Edge, Opera)
- Internet connection (to load Puck.js library)

## File Structure

```
/
├── README.md    # This file
└── test.html    # Eddystone beacon web controller
```

## Browser Compatibility

Web Bluetooth is required and supported in:
- Chrome 56+
- Edge 79+
- Opera 43+

Not supported in Firefox or Safari.
