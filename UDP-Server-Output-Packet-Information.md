Work in Progress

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
    <td colspan="8">Left Stick Y</td>
  </tr>
<tr>
    <td>[42]</td>
    <td colspan="8">Left Stick Y Inverted</td>
  </tr>
<tr>
    <td>[43]</td>
    <td colspan="8">Right Stick X</td>
  </tr>
<tr>
    <td>[44]</td>
    <td colspan="8">Right Stick Y</td>
  </tr>
<tr>
    <td>[45]</td>
    <td colspan="8">Right Stick Y Inverted</td>
  </tr>
<tr>
    <td>[46]</td>
    <td colspan="8">DPad Left Button</td>
  </tr>
<tr>
    <td>[47]</td>
    <td colspan="8">DPad Down Button</td>
  </tr>
<tr>
    <td>[48]</td>
    <td colspan="8">DPad Right Button</td>
  </tr>
<tr>
    <td>[49]</td>
    <td colspan="8">DPad Up Button</td>
  </tr>
<tr>
    <td>[50]</td>
    <td colspan="8">Square Button</td>
  </tr>
<tr>
    <td>[51]</td>
    <td colspan="8">Cross Button</td>
  </tr>
<tr>
    <td>[52]</td>
    <td colspan="8">Circle Button</td>
  </tr>
<tr>
    <td>[53]</td>
    <td colspan="8">Triangle Button</td>
  </tr>
<tr>
    <td>[54]</td>
    <td colspan="8">R1 Button</td>
  </tr>
<tr>
    <td>[55]</td>
    <td colspan="8">L1 Button</td>
  </tr>
<tr>
    <td>[56]</td>
    <td colspan="8">R2</td>
  </tr>
<tr>
    <td>[57]</td>
    <td colspan="8">L2</td>
  </tr>
<tr>
    <td>[58]</td>
    <td colspan="8">Touch 1 Active</td>
  </tr>
<tr>
    <td>[59]</td>
    <td colspan="8">Touch 1 Id</td>
  </tr>
<tr>
    <td>[60-61]</td>
    <td colspan="8">Touch 1 X</td>
  </tr>
<tr>
    <td>[62-63]</td>
    <td colspan="8">Touch 1 Y</td>
  </tr>
<tr>
    <td>[64]</td>
    <td colspan="8">Touch 2 Active</td>
  </tr>
<tr>
    <td>[65]</td>
    <td colspan="8">Touch 2 Id</td>
  </tr>
<tr>
    <td>[66-67]</td>
    <td colspan="8">Touch 2 X</td>
  </tr>
<tr>
    <td>[68-69]</td>
    <td colspan="8">Touch 2 Y</td>
  </tr>
<tr>
    <td>[70-77]</td>
    <td colspan="8">Total Micro Seconds</td>
  </tr>
<tr>
    <td>[78-81]</td>
    <td colspan="8">Accelerometer X</td>
  </tr>
<tr>
    <td>[82-85]</td>
    <td colspan="8">Accelerometer Y</td>
  </tr>
<tr>
    <td>[86-89]</td>
    <td colspan="8">Accelerometer Z Inverted</td>
  </tr>
<tr>
    <td>[90-93]</td>
    <td colspan="8">Gyro Angular Velocity Pitch</td>
  </tr>
<tr>
    <td>[94-97]</td>
    <td colspan="8">Gyro Angular Velocity Yaw</td>
  </tr>
<tr>
    <td>[98-100]</td>
    <td colspan="8">Gyro Angular Velocity Roll</td>
  </tr>
  </tbody>
</table>