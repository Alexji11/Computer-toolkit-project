# Extra Node-RED nodes

These nodes are not part of a standard Node-RED installation.
Install them via **Menu → Manage palette → Install** before importing `flows.json`.

| Node package | Version | Used for |
|---|---|---|
| `node-red-node-serialport` | x.x.x | `serial in` / `serial out`: reading data from and sending commands to the Arduino over USB (COM port) |
| `@flowfuse/node-red-dashboard` | x.x.x | Dashboard 2.0: gauges, chart, text, buttons, switch, sliders, notifications and `ui-template` (custom HTML/CSS) |

All other nodes in the flow (`function`, `inject`, `debug`) are standard Node-RED nodes.
