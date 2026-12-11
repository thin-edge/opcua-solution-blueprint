# OPC-UA Solution Blueprint

- [OPC-UA Solution Blueprint](#opc-ua-solution-blueprint)
  - [OPC-UA at a glance](#opc-ua-at-a-glance)
    - [Cumulocity's OPC-UA Device Gateway high level architecture](#cumulocitys-opc-ua-device-gateway-high-level-architecture)
    - [A word about address space and device protocols](#a-word-about-address-space-and-device-protocols)
  - [OPC-UA Demo using the ThinEdge Demo Container](#opc-ua-demo-using-the-thinedge-demo-container)
    - [Start ThinEdge Demo Container](#start-thinedge-demo-container)
    - [Deploy the opcua-server and opcua-device-gateway](#deploy-the-opcua-server-and-opcua-device-gateway)
    - [Deploy the opcua-demo-server](#deploy-the-opcua-demo-server)
    - [Deploy the opcua-device-gateway](#deploy-the-opcua-device-gateway)
    - [Connect the gateway to the opc-ua server](#connect-the-gateway-to-the-opc-ua-server)
    - [Check OPC UA Server connection and namespace](#check-opc-ua-server-connection-and-namespace)
    - [Create a device protocol to read pump metrics](#create-a-device-protocol-to-read-pump-metrics)
    - [Deploy a dashboard to display pump metrics](#deploy-a-dashboard-to-display-pump-metrics)
    - [Remove demo container](#remove-demo-container)
    - [Using the opcua-demo.sh script](#using-the-opcua-demosh-script)
  - [OPC-UA Demo with the thin-edge.io OT connector (tedge-dot)](#opc-ua-demo-with-the-thin-edgeio-ot-connector-tedge-dot)
  - [Production like deployment examples](#production-like-deployment-examples)
    - [ThinEdge Native on linux host with docker](#thinedge-native-on-linux-host-with-docker)
      - [Adjust thinEdge.io configuration to let containers access the mqtt broker](#adjust-thinedgeio-configuration-to-let-containers-access-the-mqtt-broker)
      - [Deploy the opc-ua-device-gateway](#deploy-the-opc-ua-device-gateway)
    - [ThinEdge Container Bundle](#thinedge-container-bundle)
      - [Deploy the opcua-device-gateway with the ThinEdge Container Bundle](#deploy-the-opcua-device-gateway-with-the-thinedge-container-bundle)
  - [Handling Device Protocols](#handling-device-protocols)
    - [Migrating Device Protocols](#migrating-device-protocols)

This repo should help you to quickly set up various deployment scenarios of the OPC-UA Device Gateway in combination with ThinEdge.io. It includes a demo simulating an industrial pump using ThinEdge, the OPC-UA Device Gateway, and an OPC-UA Simulation Server. In addition, it showcases examples of production-like deployments.

## OPC-UA at a glance

OPC-UA (Open Platform Communications Unified Architecture) is a machine-to-machine communication protocol for industrial automation developed by the OPC Foundation. It is designed to facilitate the exchange of data between devices and systems in industrial environments, regardless of the manufacturer or platform. OPC-UA provides a standardized way to represent and access data, making it easier for different devices and software applications to communicate with each other. It supports features such as data modeling, security, and scalability, making it a popular choice for industrial IoT applications.

Many industrial companies use OPC-UA to standardize the access to their machines and devices. You an connect multiple PLCs and other devices to a single OPC-UA server and create a unified interface that stays consistent over your machine park. It is crucial to consolidate and separate the field bus "World" from the IT world. Hence you can be sure that no third party access is disturbing the critical machine communication. Cumulocity's OPC-UA Device Gateway allows you to connect your OPC-UA enabled machines and devices to Cumulocity and leverage the benefits of a cloud-based IoT platform for monitoring, analytics, and integration with other systems.

### Cumulocity's OPC-UA Device Gateway high level architecture

![High Level Architecture](images/opcua-integration-overview.png)

### A word about address space and device protocols

When you configure the connection to an OPC-UA server using the OPC-UA Device Gateway it will automatically scan the address space of the server provide it in Cumulocity. You can browse the address space in Cumulocity,and choose which values you want to read and send to Cumulocity as measurements, events or alarms. This is done via device protocols which you can create in Cumulocity.
It is important to note that a device protocol (though you can limit it to one) is not tied to an OPC-UA server directly. Furthermore it defines a set of OPC-UA Browse paths which are evaluated against the address space of all configured OPC-UA servers.
Does a opc-ua device Gateway find a match for a browse path in the address space of one OPC-UA server, it will create a child device below that server. This means if you have the same variable in the same browse path in all your OPC-UA servers address spaces you only have to define that once and it will be automatically applied to all servers. This allows you to easily scale your OPC-UA integration to multiple machines without the need to create individual device protocols for each machine.
This even works even with just one opc-ua server, imagine a server with three pumps (like the simulation server we use in the demo) you can define one device protocol with the browse path to the pump "flow" variable but not from top level but just use the flow node. The gateway will automatically create three child devices for each pump and assign the pump speed variable to all three devices.

## OPC-UA Demo using the ThinEdge Demo Container

The ThinEdge demo container is a great way to quickly setup a demo environment for Cumulocity. It simulates a real linux device by spawning a systemd base container. It comes with pre-installed thin-edge.io installation and podman as docker host. This allows you to easily deploy the OPC-UA Device Gateway and an [OPC-UA Simulation Server](https://github.com/thin-edge/opc-ua-demo-server) simulating an industrial pump.

### Start ThinEdge Demo Container

Install the cumulocity cli like documented [here](https://goc8ycli.netlify.app/docs/installation/)

Add the tedgeExtension to the cli like documented [here](https://github.com/thin-edge/c8y-tedge)

You need some kind of docker installation to run the demo container. Please install docker desktop or docker engines like colima or Rancher Desktop.

Create a new session for the cli and provide necessary credentials etc.:

```bash
c8y session create <session-name>
```

- Activate the session (choose the session name you created beforehand):

```bash
set-session
```

- Start the demo container and give it a name (e.g. ThinEdge-cooling-line3):

```bash
c8y tedge demo start ThinEdge-cooling-line3 --features nopki
```

This will start the container and automatically register the device in your tenant. You can check this in your tenant under "Devices". The device will be created as a "ThinEdge" device type and name ThinEdge-cooling-line3.
The demo container is running a docker host (podman) on its own. You can use it to deploy the opcua-server and the gateway.

### Deploy the opcua-server and opcua-device-gateway

You have to deploy both docker-compose files to software management in your tenant. The type of the software to deploy must be container-group.

You can find both under [software](https://github.com/thin-edge/opcua-solution-blueprint/tree/main/software).

You can deploy the software using the web interface or c8y cli or like:

### Deploy the opcua-demo-server

```bash
c8y software create --name opcua-server \
--softwareType container-group \
--description "OPC-UA Demo Server to simulate an industrial pump" | \
c8y software versions create --version 0.0.1 \
--url https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-demo-server.yml
```

Please keep in mind that this docker compose uses host.containers.internal which is supported by podman which is running inside the demo container. If you want to run this on a different docker host you might need to adjust the compose file. e.g. use host.docker.internal for docker desktop on windows or mac.

### Deploy the opcua-device-gateway

Only deploy if not already installed

```bash
c8y software create \
--name opcua-device-gateway \
--softwareType container-group \
--description "Cumulocity OPC-UA Device Gateway" | \
c8y software versions create \
--version demo-container \
--url https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-device-gateway-demo-container.yml
```

Now you can install both software packages on your device ThinEdge-cooling-line3 via software management in the web interface (great to demo) or like:
Only deploy if not already installed

```bash
c8y software versions install \
--device ThinEdge-cooling-line3 \
--software opcua-server \
--version 0.0.1

c8y software versions install \
--device ThinEdge-cooling-line3 \
--software opcua-device-gateway \
--version demo-container
```

After a short while both containers should be running in the demo container. The now running opc-ua-device-gateway will automatically create a childDevice under `ThinEdge-cooling-line3` with the name `OPCUAGateway`.

### Connect the gateway to the opc-ua server

Configure a new OPC UA Server in the OPCUAGateway child device using the web UI like:

![Configure OPC UA Server](images/configure_opc_server.png)

- Name the server `OPC-UA Server Cooling Line 3`
- Server URL: `opc.tcp://opcserver:4840` is the container name of the opc-ua-demo-server in the docker-compose file. Since both containers are running in the same podman instance inside the demo container they can reach each other via container name.
- Security Policy: `None`
- Security Mode: `None`

### Check OPC UA Server connection and namespace

After saving the server configuration a new child device with the name `OPC-UA Server Cooling Line 3` should appear under device `OPCUAGateway`

To check if the connection to the server was successful you can check whether there is a new operation under control tab which says `[AUTO] Address space import from Root node`

After the address scan is finished (can take a few minutes) you should see an entry under Address Space. You can now browse the namespace of the opc-ua-demo-server.
![OPC UA Namespace](images/address_space.png)

### Create a device protocol to read pump metrics

To read metrics from the opc-ua-demo-server we need to create a device protocol. You could create a protocol from scratch using the web UI under Device types -> Device protocols but for this demo we provide a pre-configured protocol which you can directly import.

You can find the protocol file [here](./device-protocols/opcua-pump-device-protocol.json) it can also be imported using the cli like:

```bash
wget https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/device-protocols/opcua-pump-device-protocol.json -O - | c8y inventory create --name "Pump01" --type c8y_OpcuaDeviceType --template input.value
```

After importing the protocol a new device with the name Pump01 should appear in your inventory. It is automatically assigned to the OPCUAGateway device as a child device.

After import the device protocol looks like this:
![Device Protocol](./images/device_protocol.png)

- You should now be able to see the pump measurements in the device management application under the Pump01.

### Deploy a dashboard to display pump metrics

- To visualize the pump metrics we provide a pre-configured dashboard. It can be imported using the UI by creating a new dashboard in Cockpit or using the cli like:

```bash
### Get the device id of the Pump01 device
deviceId=$(c8y inventory list \
--type c8y_OpcuaDevice \
--owner device_ThinEdge-cooling-line3 | \
jq -r .id)

### Import the dashboard and replace the placeholder ###DASHBOARD_DEVICE_ID### with the actual device id of Pump01

wget https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/dashboard/dashboardPumpMO.json -O - |\
sed "s/###DASHBOARD_DEVICE_ID###/${deviceId}/g" | \
c8y inventory children create --id $deviceId --global --childType addition --template input.value
```

After importing open Cockpit Application assign the Pump device to a group, open the device. The dashboard you can find named "Pump Dashboard". It should look like this:
![Pump Dashboard](./images/pump_dashboard.png)

### Remove demo container

To remove the demo container and all its artifacts use the `opcua-demo.sh` script (see below).

### Using the opcua-demo.sh script

The `opcua-demo.sh` script combines setup and teardown into a single file. It accepts a `start` or `stop` command followed by an optional device name (default: `ThinEdge-cooling-line3`).

Make sure you have an active `c8y` session (`set-session`) before running it.

**Synopsis**

```
opcua-demo.sh <start|stop> [device-name] [--connector gateway|tedge-dot] [--debug|-v]
```

| Argument | Description |
|---|---|
| `start` / `stop` | Required. Set up or tear down the demo. |
| `device-name` | Optional. Name of the ThinEdge device (default: `ThinEdge-cooling-line3`). |
| `--connector` | Optional, `start` only. `gateway` (default): the Cumulocity OPC-UA Device Gateway. `tedge-dot`: the thin-edge.io OT connector, see [below](#opc-ua-demo-with-the-thin-edgeio-ot-connector-tedge-dot). `stop` removes either. |
| `--debug` / `-v` | Optional. Show error output from `c8y` commands (hidden by default). Useful for troubleshooting. |

**Start the demo**

Run locally:

```bash
sh opcua-demo.sh start MyDeviceName
```

Or directly from GitHub without cloning:

```bash
sh <(wget -q -O - https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/opcua-demo.sh) start MyDeviceName
```

To see full error output while starting:

```bash
sh opcua-demo.sh start MyDeviceName --debug
```

The script will:
1. Start the ThinEdge demo container and register the device in your tenant
2. Create and install the `opcua-server-<device-name>` and `opcua-device-gateway-<device-name>` software packages
3. Wait for the OPCUAGateway child device to appear and register the OPC-UA server managed object
4. Create the `Pump01-<device-name>` device protocol
5. Wait for the Pump OPC-UA device to be created and deploy the `Pump Dashboard - <device-name>` dashboard

**Stop and remove the demo**

Run locally:

```bash
sh opcua-demo.sh stop MyDeviceName
```

Or directly from GitHub:

```bash
sh <(wget -q -O - https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/opcua-demo.sh) stop MyDeviceName
```

To see full error output while stopping:

```bash
sh opcua-demo.sh stop MyDeviceName --debug
```

The script will (in order):
1. Look up the root device → OPCUAGateway → OPC-UA server → Pump device (following the device hierarchy)
2. Delete the Pump device from the inventory
3. Delete the OPC-UA server via the `opcua-mgmt-service` REST API
4. Delete the `Pump01-<device-name>` device protocol
5. Delete the `opcua-server-<device-name>` and `opcua-device-gateway-<device-name>` software packages
6. Delete the demo container and unregister the device from the tenant

## OPC-UA Demo with the thin-edge.io OT connector (tedge-dot)

Instead of the OPC-UA Device Gateway, the demo can use [tedge-dot](https://github.com/thin-edge/tedge-dot), the thin-edge.io OT connector. It runs as a native thin-edge.io service on the device and reads the OPC-UA server directly. There is no gateway container, no OPC-UA server registration in Cumulocity, and no device protocol: the data points are defined in a configuration file on the device.

```bash
sh opcua-demo.sh start MyDeviceName --connector tedge-dot
```

The script then:
1. Starts the ThinEdge demo container and the `opcua-server-<device-name>` container (demo server 0.1.0), as in the gateway demo
2. Installs the `tedge-dot-c` package (0.1.0) from the thin-edge.io community repository through software management (software type `apt`). It is the C build, which also reads the fields of the demo server's custom structure `PumpAlarmInfo`
   - Then restarts `tedge-mapper-c8y` with a shell command (`c8y_Command`). The package restarts mosquitto while the mapper subscribes to tedge-dot's flows, and a mapper that loses the broker at that moment does not subscribe again. Pump01 would then be registered without its type, `c8y_IsDevice`, commands and parameters. Once Pump01 appears, the script checks that it has its type and `c8y_IsDevice`, and restarts the mapper once more if it does not.
3. Delivers the connector configuration through **configuration management**:
   1. Fetches the device's `tedge-configuration-plugin` (its list of configuration types) with a *Get configuration* operation, adds the types `tedge-dot-points.opcua.opcua-demo-pump` (file `/etc/tedge/plugins/ot/points.d/opcua/opcua-demo-pump.toml`) and `tedge-dot-opcua-pump` (file `/etc/tedge/plugins/ot/opcua-pump.toml`) and sends the list back. The device's other types stay as they are. A type the device already lists is left alone. The types follow the naming of tedge-dot's [OT connectors plugin](https://github.com/thin-edge/tedge-dot/blob/0.1.0/doc/c8y-connector-files.md) for Device Management, so its **OT connectors** tab shows the connector file and the point library and can edit and send them.
   2. Sends the point library [`opcua-demo-pump.toml`](tedge-dot/points.d/opcua/opcua-demo-pump.toml) as `tedge-dot-points.opcua.opcua-demo-pump`: the pump's points, which OPC-UA nodes to read and how they map to Cumulocity, with the server's namespace table.
   3. Sends [`opcua-pump.toml`](tedge-dot/opcua-pump.toml) as `tedge-dot-opcua-pump`: the connector configuration for this pump. It holds the server endpoint and the output settings and takes its points from the library (`points_from = ["opcua-demo-pump"]`).

   Both are stored in the configuration repository as `<type>-<device-name>`. The device fetches them from Cumulocity, so it needs no access to GitHub and no remote shell.
4. Registers Pump01's parameter set `opcua_demo_pump_control_parameters` in the Digital Twin Manager ([`opcua-pump-parameters.json`](tedge-dot/opcua-pump-parameters.json)), so the parameters can be edited in the device's **Parameters** tab. A definition from an older config is replaced; without the DTM service the script warns and goes on
5. Waits for the `Pump01` child device and deploys the `Pump Dashboard - <device-name>` dashboard on it

To change what is read, edit `tedge-dot-points.opcua.opcua-demo-pump` (the points) or `tedge-dot-opcua-pump` (endpoint, output, or points of this pump only) in the device's **Configuration** tab (or the repository entry) and send it again. tedge-dot notices the changed file within a few seconds and reloads it; nothing restarts. To restart the service after each update instead, add `service = 'tedge-dot'` to the type's entry in `tedge-configuration-plugin` ([thin-edge.io configuration management](https://thin-edge.github.io/thin-edge.io/operate/c8y/configuration-management/)).

Pump01 publishes the data the gateway's device protocol publishes, and more, to show what tedge-dot can do. The connector groups the measurements itself (`output = "group"`, [grouped output](https://github.com/thin-edge/tedge-dot/blob/0.1.0/doc/measurement-output.md)). Each point names its measurement `type`, and the fragment defaults to the type, so each group is one Cumulocity measurement. Each group shows another way tedge-dot reads and groups values:

| OPC-UA variables | Read | Cumulocity |
|---|---|---|
| `activeAlarm` | subscription (sampling 1 s, queue 10) | alarm `pumpAlert` (CRITICAL, "Pump in alert state") while the value is not 0, cleared when it returns to 0 |
| `status` | subscription | event `pumpState` ("Pump state Running") whenever the status changes |
| `AlarmInfo.AlarmType`, a field of the custom structure `PumpAlarmInfo` | subscription | one alarm per alarm type while it is active: `pumpFilterClogged`, `pumpOilLow` (MAJOR), `pumpBearingOverheated`, `pumpPowerFailure`, `pumpLeakage` (CRITICAL). The enum code is mapped to the type's name |
| `lastCommand`, `commandSuccess` | subscription | event `pumpCommand` ("Command resetFilter") per command; alarm `pumpCommandFailed` (MAJOR) while the pump rejects a command |
| `operatingLevel`, `flow`, `power` | subscription | measurement `process`: values pushed within 500 ms go into one measurement (`grouping = { by = "frame" }`) |
| `inflowTemperature`, `bearingTemperature` | polled every 2 s | measurement `temperature`: every 10 s the time-weighted mean, minimum and maximum (`grouping = { aggregate, every }`), as series `<variable>_mean`, `_min` and `_max` |
| `runHours`, `filterState`, `oilLevel` | polled every 10 s | measurement `maintenance`: one per poll (`grouping` by `"time"`, the default), only when a value moved by its deadband, and at least once a minute (`report`) |
| `AlarmInfo.AlarmCount`, `.RemainingSeconds`, `.Severity` | polled every 5 s | measurement `alarmInfo` (`alarmCount`, `remainingSeconds`, `severity`), when a value changes |
| `defaultOperatingLevel`, `filterDegradationRate`, `autoResetMinutes` | subscription | device parameters: fragment `opcua_demo_pump_control_parameters`, editable in the **Parameters** tab. A change is written to the server |
| methods `startPump`, `stopPump`, `resetFilter`, `changeOil`, `setOperatingLevel` | called on request | the `ot_call_method` command (see below) |

The series are named after the variables, with the units of the device protocol. The measurement types and fragments are the group names, so the script adapts the Pump Dashboard to them when it deploys it (`TEDGE_DOT_DASHBOARD_MAP` in `opcua-demo.sh`); the temperature charts show the means.

To call a method, publish an `ot_call_method` command on the device, for example `resetFilter` or `setOperatingLevel` with its level:

```bash
tedge mqtt pub -r te/device/Pump01///cmd/ot_call_method/c1 '{"status":"init","point":"resetFilter"}'
tedge mqtt pub -r te/device/Pump01///cmd/ot_call_method/c2 '{"status":"init","point":"setOperatingLevel","arguments":[60]}'
```

The child device is named `Pump01` (external id `<device-name>:device:Pump01`) and has the type `opcua-demo-pump`. To read more variables, add points to the library `opcua-demo-pump.toml`, or to `opcua-pump.toml` as `[[device.point]]` for this pump only (a point with an id the library has changes only the fields it names). The files' comments and the [tedge-dot README](https://github.com/thin-edge/tedge-dot) explain the format. `stop` works the same for both connectors and also deletes the three configuration repository entries. The `tedge-dot-c` software entry is named after the package and the parameter definition after the device type, so both are shared between demos and `stop` leaves them in place.

Notes:
- Units: each point's `unit` reaches Cumulocity as thin-edge.io measurement metadata (`te/device/<device>///m/<type>/meta`, retained), published by the connector.
- `TEDGE_DOT_VERSION` selects another package version. The config is written and tested for 0.1.0. It uses the option names of 0.0.21 (`output = "group"`, `grouping`, `meta.measurement.type`), so it needs 0.0.21 or later: 0.0.20 refuses it (`unknown key 'grouping'`) and reads nothing.
- Namespaces: the library records the server's namespace table (`[library] namespaces`), and `opcua-pump.toml` records it for the device's own points (`protocol_address.namespaces`). After each connect tedge-dot reads the server's `NamespaceArray` and translates every `ns=` index through the namespace URI, so `ns=2` always means `http://www.cumulocity.com`, even on a server that lists it at another index. A NodeId whose index is not in the table is a configuration error.
- `TEDGE_DOT_PACKAGE=tedge-dot-rs` installs the Rust build instead. It reads the same points, including the `PumpAlarmInfo` fields.
- A demo started with an earlier version of this script keeps its old config and package: its Pump01 has no parameters (no **Parameters** tab), no typed alarms, and no `alarmInfo` measurement. Run `stop` and `start` for that device again to get the current config. To keep the device, install `tedge-dot-c` 0.1.0, add the type `tedge-dot-points.opcua.opcua-demo-pump` to its `tedge-configuration-plugin` as above, and send it the library, then the current `tedge-dot-opcua-pump` config.
- When the library's writable points change, render the parameter definition again and replace `opcua-pump-parameters.json`. From the `tedge-dot` folder: `TEDGE_DOT_POINT_LIBRARY_PATH=$PWD/points.d tedge-dot describe --compact -c opcua-pump.toml`.
- The demo server's alarm events (`PumpAlarmEventType`) and history are not read: tedge-dot has no OPC UA event subscriptions or HistoryRead yet. The typed alarms come from the `PumpAlarmInfo` structure instead.
- The library addresses nodes by NodeId, not by browse path. The demo server creates its nodes in a fixed order, so Pump01's NodeIds are stable; the `DataTypes` nodes have string ids (`ns=2;s=DataTypes.AlarmInfo`).
- Running the script without a terminal (e.g. in CI): set `CI=1`. Otherwise `c8y tedge demo start` reads device names from standard input and bootstraps nothing.

## Production like deployment examples

### ThinEdge Native on linux host with docker

In production you will install thinEdge.io natively on a linux machine.
Install instructions can be found [here](https://thin-edge.github.io/thin-edge.io/install/).

In addition this machine will run docker host the opc-ua-device-gateway and opc-ua server containers.
Instructions how to setup docker can be found [here](https://docs.docker.com/engine/install/).

#### Adjust thinEdge.io configuration to let containers access the mqtt broker

To allow the containers to access the native thinEdge mqtt broker we need to adjust the thinEdge configuration like described [here](https://thin-edge.github.io/thin-edge.io/operate/configuration/mosquitto-configuration/#mosquitto-bind-address).

- Execute the following commands on your thinEdge host:

```
sudo tedge disconnect c8y
sudo tedge config set mqtt.bind.address 0.0.0.0
sudo tedge connect c8y
```

to bind the mqtt broker to all interfaces.

#### Deploy the opc-ua-device-gateway

You can deploy the opcua-device-gateway container on the native docker host using the [docker-compose-opcua-device-gateway-tedge-native.yml](https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-device-gateway-tedge-native.yml).

```bash
c8y software create \
--name opcua-device-gateway \
--softwareType container-group \
--description "Cumulocity OPC-UA Device Gateway" | \
c8y software versions create \
--version native \
--url https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-device-gateway-tedge-native.yml
```

If you have already a software this command might fail. Then you just have to create a new version of the existing software. You can also upload the compose file via the web interface as a new version or use the cli to create a new version like:

```bash
c8y software get --id opcua-device-gateway | c8y software versions create --version native --url https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-device-gateway-tedge-native.yml
```

### ThinEdge Container Bundle

You can run thinEdge.io as a container using the ThinEdge Container Bundle. Instructions can be found [here](https://github.com/thin-edge/tedge-container-bundle).

On your docker host execute:

```bash
docker volume create device-certs
docker volume create tedge
docker network create tedge
```

Please make sure you have no leftover data in the device-certs volume from previous thinEdge container bundle installations. If you have you can remove it via:

```bash
docker volume rm device-certs
docker volume create device-certs
```

If you have the cumulocity CA-Feature enabled you can create a ca certificate like described [here](https://cumulocity.com/docs/device-certificate-authentication/certificate-authority/#creating-a-ca-certificate-via-the-ui).

After the ca certificate is created you can create a new device registration via the UI (Devices -> Registration -> General).
![Device Registration](./images/device_registration.png)
The Device ID has to match the DEVICE_ID (tedge-container-bundle) in the docker-compose file below.
The one time password you enter must be exported as an environment variable like that (it will be picked up by the container).

```bash
export DEVICE_ONE_TIME_PASSWORD=<your-one-time-password>
```

Download the [docker-compose-tedge-container-bundle](https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-tedge-container-bundle.yml) file from this repo and place it on your docker host.

```bash
wget https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-tedge-container-bundle.yml
```

Adjust the environment variables in the compose file according to your setup (DEVICE_ID, TEDGE_C8Y_URL, ...) and execute:

```bash
docker compose -f ./docker-compose-tedge-container-bundle.yml up -d
```

#### Deploy the opcua-device-gateway with the ThinEdge Container Bundle

Using the the opcua-device-gateway-container with the ThinEdge Container Bundle has one caveat. You must also configure the environment variable TEDGE_C8Y_URL (<your-tenant>.cumulocity.com. !!! without https://) in the docker-compose file to point to your Cumulocity tenant. Hence it cannot run as a generic container like the other examples. This will change in the next release of the opcua-device-gateway.

Find an example docker compose to run the opcua-device-gateway with the container-bundle in this repo under software [docker-compose-opcua-device-gateway-container-bundle.yml](https://raw.githubusercontent.com/thin-edge/opcua-solution-blueprint/refs/heads/main/software/docker-compose-opcua-device-gateway-container-bundle.yml)

You can deploy it via software management like in the examples above but you need to make sure that the C8Y_BASEURL (https://<your-tenant>.cumulocity.com) environment variable is set correctly in the docker-compose file.

## Handling Device Protocols

Device Protocols configure which OPC-UA nodes should be read and transferred to a Cumulocity. You map values to measurements, events or alarms. How tocreate device protocols is described in the [OPC-UA Device Protocols](https://cumulocity.com/docs/device-integration/opcua/#device-protocols).

### Migrating Device Protocols

If you want to migrate device protocols from one tenant to another you can use the c8y cli to export and import them. Device Protocols are just managed objects in the inventory with type `c8y_OpcuaDeviceType`. You need to know the device id of the device protocol you want to export. You can find it in the url when opening the device protocol in the UI. Or you can list all device protocols using the cli like:

Set the export tenant where you want to extract the device protocols for the cli.

```bash
set-session export-tenant
```

List all device protocols:

```bash
c8y inventory list --type c8y_OpcuaDeviceType  | jq '{name: .com_cumulocity_opcua_common_model_mapping_DeviceType.name, id}'
```

Export the protocol and remove all not needed objects

```bash
c8y inventory get --id <device-protocol-id> --raw | jq '{com_cumulocity_opcua_common_model_mapping_DeviceType, type}' > device_protocol.json
```

Set the session to the import tenant

```bash
set-session import-tenant
```

Import the device protocol to the new tenant

```bash
c8y inventory create --data device_protocol.json
```
