---
name: servo_control
description: Control Feetech/SCServo serial servos (SMS, STS, SCS series) via natural language commands.
metadata: {"nanobot":{"emoji":"🦾"}}
---

# Servo Control

Control Feetech servos over serial communication using the servo tools.

## Hardware discovery (always first)

Call `robot_info()` at session start — returns joint names, IDs, angle ranges, sensors, and cameras.
Use joint names (e.g. `"base"`) wherever a servo ID is accepted.
Call `robot_status()` (no args) each loop iteration — compact snapshot of all joints + GPIO (~80 tokens).

## Mandatory workflow

Always follow this sequence:

1. **Discover** — call `robot_info` to learn joint names, IDs, and limits
2. **Connect** — call `servo_connect` with the correct port (from robot_info output)
3. **Ping** — verify the servo responds before any writes
4. **Operate** — read status or write positions using joint names or IDs
5. **Disconnect** — release the serial port when done

## Connecting

| Platform | Port example |
|----------|-------------|
| Windows  | `COM3`, `COM4`, … |
| Linux    | `/dev/ttyUSB0`, `/dev/ttyACM0` |

Default baud rate is **1000000** (1 Mbps). Do not change unless you know the servo is configured differently.

Servo type options:
- `sms_sts` — SMS and STS series (default)
- `scscl` — SCS series (older CL protocol)

## Position and speed

- **Position range**: 0–4095 for SMS_STS/STS servos (0 = 0°, 2048 = 180°, 4095 = 360°)
- **Speed = 0** means maximum speed; set a value > 0 for controlled, slower movement
- **acc = 0** means maximum acceleration

## Example workflows

### Basic: move servo 1 to center

```
servo_connect(port="COM3")
servo_ping(servo_id=1)
servo_write_position(servo_id=1, position=2048)
servo_disconnect()
```

### Read current state before moving

```
servo_connect(port="COM3")
servo_ping(servo_id=1)
servo_read_status(servo_id=1)       # check current position
servo_write_position(servo_id=1, position=1024, speed=500)
servo_disconnect()
```

### Move multiple servos simultaneously

Use `servo_sync_write` instead of looping `servo_write_position` — it sends one packet for all servos:

```
servo_connect(port="COM3")
servo_sync_write(servos=[
  {"id": 1, "position": 1024, "speed": 300},
  {"id": 2, "position": 3072, "speed": 300},
  {"id": 3, "position": 2048, "speed": 300}
])
servo_disconnect()
```

### Read multiple servos

```
servo_connect(port="COM3")
servo_sync_read(servo_ids=[1, 2, 3])
servo_disconnect()
```

## Error handling

Always inspect the result string. Errors begin with `"Error:"` and describe either:
- **Serial/timeout errors** — check cable, port name, baud rate
- **Servo-side faults** — check servo ID, power supply, angle limits

If `servo_ping` fails, do not proceed with writes — the servo is unreachable.

## Tips

- If unsure of the port, ask the user rather than guessing
- Servo IDs are set in the servo's EPROM; default from factory is usually 1
- Positions outside 0–4095 may be rejected or cause unexpected motion — always clamp
- After `servo_disconnect`, the port is free for other programs; reconnect if needed
