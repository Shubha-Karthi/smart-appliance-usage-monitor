# Smart Appliance Usage Monitoring with Auto-Cutoff

This project monitors whether an electrical appliance is being used or not.  
If the appliance is ON but no human activity is detected near it, the system automatically turns OFF the appliance after a fixed time to save power.

## Features
- Detects appliance power usage
- Detects human presence using PIR sensor
- Automatically turns OFF unused appliance
- Saves electricity
- Low-cost and simple design

## Components Used
- Arduino UNO
- ACS712 Current Sensor
- PIR Motion Sensor
- Relay Module
- Buzzer (optional)
- Power Supply
- Wires

## Working
1. The current sensor checks if appliance is ON.
2. PIR sensor checks human presence.
3. If appliance is ON but no motion is detected for a certain time:
   - Buzzer gives warning
   - Relay cuts OFF power automatically

## Applications
- Home appliances
- Offices
- Hostels
- Labs
- Classrooms

## Advantages
- Prevents energy wastage
- Automatic operation
- Low cost
- Easy to implement

## Future Enhancements
- Bluetooth control
- Mobile app
- LCD display
- IoT cloud monitoring

## Author
Shubhakarini K – EEE Student(Final Year)
