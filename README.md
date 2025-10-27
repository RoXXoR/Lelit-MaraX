# Lelit MaraX ESPHome Integration

ESPHome configuration for the XIAO-ESP32-C3 to read serial data from the Lelit MaraX espresso machine and publish sensor values to MQTT.

## Features

This project reads ASCII serial data from the Lelit MaraX and extracts:

- **Mode**: Coffee (C) or Vapour/Steam (V) priority mode
- **Version**: Software version (e.g., 1.19)
- **Steam Temperature**: Current steam temperature in °C
- **Target Steam Temperature**: Target steam temperature in °C
- **Heat Exchanger Temperature**: Current heat exchanger temperature in °C
- **Heating Boost Countdown**: Countdown for fast heating mode (1500-0)
- **Heating Element State**: On/Off binary state

## Hardware Setup

### XIAO-ESP32-C3 Connections

- **GPIO20 (RX) - Inverted Signal**: Connect to the Lelit MaraX serial TX pin (receiving only)
- **GND**: Connect to ground
- **3.3V**: Connect to VCC (if needed)

**Note**: This configuration only receives data (RX-only). The signal is inverted to handle RS-232 level conversion. No TX connection is needed as this is a monitor-only implementation.

The serial connection is 9600 baud, 8N1 (8 data bits, no parity, 1 stop bit).

### Finding the Serial Port on Lelit MaraX

The Lelit MaraX uses a serial interface for diagnostics. You'll need to locate the serial port connection inside the machine. **Warning**: This may require opening the machine and working with electrical components. If you're not comfortable with this, consult a professional.

## Configuration

### 1. Clone or download this project

### 2. Create secrets.yaml

Create a `secrets.yaml` file with your configuration:

```yaml
wifi_ssid: "your-wifi-network"
wifi_password: "your-wifi-password"
mqtt_broker: "your-mqtt-broker.local"
```

**Note**: MQTT username/password, OTA password, and API key are optional and only needed if you want those features enabled.

### 3. Flash the firmware

Using ESPHome Dashboard or command line:

```bash
esphome compile lelit-marax.yaml
esphome upload lelit-marax.yaml
```

Or using ESPHome web dashboard:
```bash
esphome run lelit-marax.yaml
```

## Serial Protocol

The Lelit MaraX sends data in the following format:

```
C1.19,116,124,095,0560,0
```

Field breakdown:
- `C1.19` - C for Coffee mode, 1.19 is the software version (V for Vapour mode)
- `116` - Actual steam temperature in Celsius
- `124` - Target steam temperature in Celsius
- `095` - Actual heat exchanger temperature in Celsius
- `0560` - Heating boost countdown (1500-0, 0 means not boosting)
- `0` - Heating element state (0=Off, 1=On)

## Sensor Unavailability Monitoring

The configuration includes automatic timeout detection:

- If no data is received from the Lelit MaraX for 30 seconds, all sensors are automatically set to unavailable
- Temperature sensors report as `NAN` (Not a Number)
- Binary sensors report as `false`
- The system checks for data every 10 seconds
- Sensors are updated in real-time as soon as data flow resumes

This ensures Home Assistant accurately reflects the connection status between the ESP32 and the espresso machine.

## MQTT Topics

Sensors are published via the ESPHome native API (default) or MQTT:

**Text Sensors:**
- `Lelit Priority Mode` - Coffee/Vapour mode
- `Lelit Software Version` - Software version

**Temperature Sensors:**
- `Steam Temperature` (°C)
- `Target Steam Temperature` (°C)
- `Heat Exchanger Temperature` (°C)
- `Heating Boost Countdown` (seconds)

**Binary Sensors:**
- `Heating Element` - On/Off state

## Home Assistant Integration

The ESPHome native API is enabled by default. Connect via ESPHome Dashboard or add to Home Assistant using the ESPHome integration. No MQTT is required for native integration, though MQTT is also available if preferred.

## Current Implementation Status

✅ **Implemented:**
- UART serial communication with inverted signal (RX-only on GPIO20)
- Real-time parsing of Lelit MaraX protocol data
- All sensor values extracted and published
- Automatic timeout detection (30 seconds)
- Global variable tracking for last data reception
- Interval-based monitoring for sensor availability
- WiFi fallback hotspot
- OTA update support
- ESPHome native API for Home Assistant

⚠️ **Configuration Requirements:**
- WiFi credentials must be configured in `secrets.yaml`
- MQTT broker address required if using MQTT
- GPIO20 connection to Lelit MaraX serial port
- Signal inversion enabled for RS-232 compatibility

## Troubleshooting

### No serial data received

1. Verify the GPIO20 (RX) connection to the Lelit MaraX
2. Check that the Lelit MaraX is powered on and serial output is enabled
3. Verify signal inversion is working (check `Lelit Raw Data` sensor)
4. Review the UART debug logs in ESPHome

### Sensors showing as unavailable

1. Check if data timeout interval (30s) has been exceeded
2. Verify the serial connection is stable
3. Check if the Lelit MaraX is sending data
4. Review the `last_data_received` timestamp

### Parsing errors

1. Check the serial data format matches the expected protocol
2. Review the UART debug logs to see raw received data
3. Verify baud rate is 9600 and signal is inverted

### WiFi connection issues

1. Verify WiFi credentials in `secrets.yaml`
2. Check if fallback hotspot appears (connect to "Lelit MaraX Fallback")
3. Review WiFi connection logs

## License

This project is provided as-is for integration with the Lelit MaraX espresso machine.




