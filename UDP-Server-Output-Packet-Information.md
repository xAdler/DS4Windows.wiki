## Work in Progress

<table>
  <thead>
  <tr>
    <th>Byte Index</th>
    <th>bit 7</th>
    <th>bit 6</th>
    <th>bit 5</th>
    <th>bit 4</th>
    <th>bit 3</th>
    <th>bit 2</th>
    <th>bit 1</th>
    <th>bit 0</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td>[0-3]</td>
    <td colspan="8">"DSUS"</td>
  </tr>
<tr>
    <td>[4-5]</td>
    <td colspan="8">Protocol Version (1001)</td>
  </tr>
<tr>
    <td>[6-7]</td>
    <td colspan="8">Buffer Length (84)</td>
  </tr>
<tr>
    <td>[8-11]</td>
    <td colspan="8">CRC32</td>
  </tr>
<tr>
    <td>[12-15]</td>
    <td colspan="8">Server Id</td>
  </tr>
<tr>
    <td>[16-19]</td>
    <td colspan="8">PadDataRsp (0x1000002)</td>
  </tr>
<tr>
    <td>[20]</td>
    <td colspan="8">PadId (0 - 3)</td>
  </tr>
<tr>
    <td>[21]</td>
    <td colspan="8">PadState</td>
  </tr>
<tr>
    <td>[22]</td>
    <td colspan="8">Model</td>
  </tr>
<tr>
    <td>[23]</td>
    <td colspan="8">Connection Type</td>
  </tr>
<tr>
    <td>[24-29]</td>
    <td colspan="8">Mac Address</td>
  </tr>
<tr>
    <td>[30]</td>
    <td colspan="8">Battery Status</td>
  </tr>
<tr>
    <td>[31]</td>
    <td colspan="8">Pad IsActive (0,1)</td>
  </tr>
<tr>
    <td>[32-35]</td>
    <td colspan="8">Hid Report Packet Counter</td>
  </tr>
<tr>
    <td>[36]</td>
    <td>Dpad Left</td>
    <td>Dpad Down</td>
    <td>Dpad Right</td>
    <td>Dpad Up</td>
    <td>Options</td>
    <td>R3</td>
    <td>L3</td>
    <td>Share</td>
  </tr>
<tr>
    <td>[37]</td>
    <td>Square</td>
    <td>Cross</td>
    <td>Circle</td>
    <td>Triangle</td>
    <td>R1</td>
    <td>L1</td>
    <td>R2Btn</td>
    <td>L2Btn</td>
  </tr>
<tr>
    <td>[38]</td>
    <td colspan="8">PS</td>
  </tr>
<tr>
    <td>[39]</td>
    <td colspan="8">Touch Button</td>
  </tr>
<tr>
    <td>[40]</td>
    <td colspan="8">Left Stick X</td>
  </tr>
<tr>
    <td>[41]</td>
    <td colspan="8">Left Stick Y Inverted</td>
  </tr>
    <td>[42]</td>
    <td colspan="8">Right Stick X</td>
  </tr>
<tr>
    <td>[43]</td>
    <td colspan="8">Right Stick Y Inverted</td>
  </tr>
    <td>[44]</td>
    <td colspan="8">DPad Left Button</td>
  </tr>
<tr>
    <td>[45]</td>
    <td colspan="8">DPad Down Button</td>
  </tr>
<tr>
    <td>[46]</td>
    <td colspan="8">DPad Right Button</td>
  </tr>
<tr>
    <td>[47]</td>
    <td colspan="8">DPad Up Button</td>
  </tr>
<tr>
    <td>[48]</td>
    <td colspan="8">Square Button</td>
  </tr>
<tr>
    <td>[49]</td>
    <td colspan="8">Cross Button</td>
  </tr>
<tr>
    <td>[50]</td>
    <td colspan="8">Circle Button</td>
  </tr>
<tr>
    <td>[51]</td>
    <td colspan="8">Triangle Button</td>
  </tr>
<tr>
    <td>[52]</td>
    <td colspan="8">R1 Button</td>
  </tr>
<tr>
    <td>[53]</td>
    <td colspan="8">L1 Button</td>
  </tr>
<tr>
    <td>[54]</td>
    <td colspan="8">R2</td>
  </tr>
<tr>
    <td>[55]</td>
    <td colspan="8">L2</td>
  </tr>
<tr>
    <td>[56]</td>
    <td colspan="8">Touch 1 Active</td>
  </tr>
<tr>
    <td>[57]</td>
    <td colspan="8">Touch 1 Id</td>
  </tr>
<tr>
    <td>[58-59]</td>
    <td colspan="8">Touch 1 X</td>
  </tr>
<tr>
    <td>[60-61]</td>
    <td colspan="8">Touch 1 Y</td>
  </tr>
<tr>
    <td>[62]</td>
    <td colspan="8">Touch 2 Active</td>
  </tr>
<tr>
    <td>[63]</td>
    <td colspan="8">Touch 2 Id</td>
  </tr>
<tr>
    <td>[64-65]</td>
    <td colspan="8">Touch 2 X</td>
  </tr>
<tr>
    <td>[66-67]</td>
    <td colspan="8">Touch 2 Y</td>
  </tr>
<tr>
    <td>[68-75]</td>
    <td colspan="8">Total Micro Seconds</td>
  </tr>
<tr>
    <td>[76-79]</td>
    <td colspan="8">Accelerometer X</td>
  </tr>
<tr>
    <td>[80-83]</td>
    <td colspan="8">Accelerometer Y</td>
  </tr>
<tr>
    <td>[84-87]</td>
    <td colspan="8">Accelerometer Z Inverted</td>
  </tr>
<tr>
    <td>[88-91]</td>
    <td colspan="8">Gyro Angular Velocity Pitch</td>
  </tr>
<tr>
    <td>[92-95]</td>
    <td colspan="8">Gyro Angular Velocity Yaw</td>
  </tr>
<tr>
    <td>[96-99]</td>
    <td colspan="8">Gyro Angular Velocity Roll</td>
  </tr>
  </tbody>
</table>

### Struct based version

For ease of use and better documentation, a struct based message handler is now used in DS4Windows. The information is placed in a defined struct and then copied over to a byte array that is then transmitted. The struct based version is slightly faster due to some design choices but I am sure the older array based version can be improved.

```
[StructLayout(LayoutKind.Explicit, Size = 100)]
unsafe struct PadDataRspPacket
{
    // Header section
    [FieldOffset(0)]
    public fixed byte initCode[4];
    [FieldOffset(4)]
    public ushort protocolVersion;
    [FieldOffset(6)]
    public ushort messageLen;
    [FieldOffset(8)]
    public int crc;
    [FieldOffset(12)]
    public uint serverId;
    [FieldOffset(16)]
    public uint messageType;

    // Pad meta section
    [FieldOffset(20)]
    public byte padId;
    [FieldOffset(21)]
    public byte padState;
    [FieldOffset(22)]
    public byte model;
    [FieldOffset(23)]
    public byte connectionType;
    [FieldOffset(24)]
    public fixed byte address[6];
    [FieldOffset(30)]
    public byte batteryStatus;
    [FieldOffset(31)]
    public byte isActive;
    [FieldOffset(32)]
    public uint packetCounter;

    // Primary controls
    [FieldOffset(36)]
    public byte buttons1;
    [FieldOffset(37)]
    public byte buttons2;
    [FieldOffset(38)]
    public byte psButton;
    [FieldOffset(39)]
    public byte touchButton;
    [FieldOffset(40)]
    public byte lx;
    [FieldOffset(41)]
    public byte ly;
    [FieldOffset(42)]
    public byte rx;
    [FieldOffset(43)]
    public byte ry;
    [FieldOffset(44)]
    public byte dpadLeft;
    [FieldOffset(45)]
    public byte dpadDown;
    [FieldOffset(46)]
    public byte dpadRight;
    [FieldOffset(47)]
    public byte dpadUp;
    [FieldOffset(48)]
    public byte square;
    [FieldOffset(49)]
    public byte cross;
    [FieldOffset(50)]
    public byte circle;
    [FieldOffset(51)]
    public byte triangle;
    [FieldOffset(52)]
    public byte r1;
    [FieldOffset(53)]
    public byte l1;
    [FieldOffset(54)]
    public byte r2;
    [FieldOffset(55)]
    public byte l2;

    // Touch 1
    [FieldOffset(56)]
    public byte touch1Active;
    [FieldOffset(57)]
    public byte touch1PacketId;
    [FieldOffset(58)]
    public ushort touch1X;
    [FieldOffset(60)]
    public ushort touch1Y;

    // Touch 2
    [FieldOffset(62)]
    public byte touch2Active;
    [FieldOffset(63)]
    public byte touch2PacketId;
    [FieldOffset(64)]
    public ushort touch2X;
    [FieldOffset(66)]
    public ushort touch2Y;

    // Accel
    [FieldOffset(68)]
    public ulong totalMicroSec;
    [FieldOffset(76)]
    public float accelXG;
    [FieldOffset(80)]
    public float accelYG;
    [FieldOffset(84)]
    public float accelZG;

    // Gyro
    [FieldOffset(88)]
    public float angVelPitch;
    [FieldOffset(92)]
    public float angVelYaw;
    [FieldOffset(96)]
    public float angVelRoll;
}
```

https://github.com/Ryochan7/DS4Windows/blob/ef6f5b1d2f8337e48a3f2c00025b007175662094/DS4Windows/DS4Control/UdpServer.cs#L68