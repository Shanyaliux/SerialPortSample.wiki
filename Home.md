# Get started quickly

## Install

Edit the `build.gradle` file and add the following dependencies.

```groovy
repositories {
  google()
  mavenCentral()
}

dependencies {
    implementation 'cn.shanyaliux.serialport:serialport:4.1.8'
}
```

<details>
<summary>Versions below 4.1.7</summary>


#### Add `JitPack` repository


##### Add the `JitPack` repository to your build file

```groovy
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

#### Add dependencies

##### Domestic

```groovy
dependencies {
    implementation 'com.gitee.Shanya:SerialPortSample:4.1.6' 
}
```

##### Abroad

```groovy
dependencies {
    implementation 'com.github.Shanyaliux:SerialPortSample:4.1.6' 
}
```

</details>



## Usage

### Build SerialPort

```Kotlin
val serialPort = SerialPortBuilder.build(this)
```

### Devices discovery

Use the method `doDiscovery(context)` to search for devices:

```kotlin
serialPort.doDiscovery(this)
```

Use the methods `getPairedDevicesListBD()` and `getUnPairedDevicesListBD()` to get search results:

```kotlin
serialPort.getPairedDevicesListBD()		//Get the list of paired devices
serialPort.getUnPairedDevicesListBD()	//Get the list of unpaired devices
```

==If the search does not end, the obtained list of unpaired devices may be empty or incomplete.==

### Connect the device

Setting the correct UUID is a necessary step to successfully connect the device and complete the communication.

#### Set legacy device UUID

```kotlin
serialPort.setLegacyUUID("00001101-0000-1000-8000-00805F9B34FB")
```

#### Set Bluetooth Low Energy device UUID

```kotlin
serialPort.setBleReadUUID("0000ffe1-0000-1000-8000-00805f9b34fb")
serialPort.setBleSendUUID("0000ffe1-0000-1000-8000-00805f9b34fb")
```

If your receiving and sending UUIDs are the same, you can use the following method:

```kotlin
serialPort.setBleUUID("0000ffe1-0000-1000-8000-00805f9b34fb")
```

>In most cases, BLE devices need to set UUID. For specific UUID, you can check the manual or consult the seller.
>
>In addition, you can also use the method `printPossibleBleUUID()` to print out a feasible UUID, and try it yourself:
>
>```kotlin
>serialPort.printPossibleBleUUID()
>```

#### Establish connection

Use the method `openDiscoveryActivity()` to open the built-in search page and select a device to connect to:

```kotlin
serialPort.openDiscoveryActivity()
```

**What if you don't want to use the built-in search page?**

You can set up a custom search page or connect directly using the device address. See .

### Receive message

Use the method `setReceivedDataCallback(receivedDataCallback)` to set up a received message listener:

```kotlin
serialPort.setReceivedDataCallback { data ->

        }
```

### Send a message

Send a message using the method `sendData(data)`:

```kotlin
serialPort.sendData("Hello World")
```

**At this point, you can quickly develop a Bluetooth application that can basically send and receive data. Of course, `SerialPort` has many more functions, please continue reading the documentation.**


# Configuration

## Debug mode

When debugging the program, we can turn on the debugging mode, which will print a variety of log information, and turn off this switch when the APP is officially released to reduce resource overhead. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
            .isDebug(true)
            .build(this)
```

## Discovery time

This method is used to modify the length of time to perform a device scan. The settings are as follows:

```kotlin
serialPort.setDiscoveryTime(10000)	//The parameter unit is milliseconds
```



## Auto reconnect

### Reconnect at startup

After this function is enabled, an automatic reconnection will be performed when the instance is built, and the reconnected device will be the last **successfully connected** device. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
            .autoConnect(true)
            .build(this)
```

### Automatic reconnection at intervals

After this function is turned on, it will automatically reconnect once after a period of time (the time can be set by yourself), and the reconnected device is the last **successfully connected** device. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
			//The second parameter is the interval time, 
			//if not specified, the default is 10000 milliseconds
            .setAutoReconnectAtIntervals(true, 10000)
            .build(this)
```

## Ignore unnamed devices

When this feature is turned on, devices with empty device names are automatically ignored when searching for devices. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
            .isIgnoreNoNameDevice(true)
            .build(this)
```

> For some Bluetooth devices, the device name may be empty when connecting for the first time. Please turn on this function depending on the situation.



## Automatically open the search interface

After enabling this function, when sending data, if it finds that the device is not connected, it will automatically open the built-in search page. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
            .autoOpenDiscoveryActivity(true)
            .build(this)
```



## Automatic conversion of hexadecimal data

When this function is turned on, when the received data is in hexadecimal, it will be automatically converted into a string. The settings are as follows:

```kotlin
val serialPort = SerialPortBuilder
            .autoHexStringToString(true)
            .build(this)
```

> Of course, you can also do the conversion manually using the method `hexStringToString(hexString)`:
>
> ```kotlin
> string = serialPort.hexStringToString(hexString)
> ```



## Built-in search page to choose connection method

After enabling this function, when you click the device to connect on the built-in page, you can manually select the connection method. But please note that if your device does not support the connection method you selected, the connection will not be successful.

```kotlin
val serialPort = SerialPortBuilder
            .setOpenConnectionTypeDialogFlag(true)
            .build(this)
```



## Configurator

Configuration You can pass the above multiple configurations into `SerialPortBuilder` at one time.

```kotlin
val config = SerialPortConfig()
val serialPort = SerialPortBuilder
            .setConfig(config)
            .build(this)
```

The parameters that can be set by the configurator are shown in the following table:

|          parameter           |               default                |                   optional                   |
| :--------------------------: | :----------------------------------: | :------------------------------------------: |
|            debug             |                false                 |                 true / false                 |
|         UUID_LEGACY          | 00001101-0000-1000-8000-00805F9B34FB |                                              |
|           UUID_BLE           | 00001101-0000-1000-8000-00805F9B34FB |                                              |
|        UUID_BLE_READ         |                                      |                                              |
|        UUID_BLE_SEND         |                                      |                                              |
|         autoConnect          |                false                 |                 true / false                 |
|        autoReconnect         |                false                 |                 true / false                 |
|     reconnectAtIntervals     |                10000                 |                                              |
|  autoOpenDiscoveryActivity   |                false                 |                 true / false                 |
|    autoHexStringToString     |                false                 |                 true / false                 |
|         readDataType         |        SerialPort.READ_STRING        | SerialPort.READ_STRING / SerialPort.READ_HEX |
|         sendDataType         |        SerialPort.SEND_STRING        | SerialPort.SEND_STRING / SerialPort.SEND_HEX |
|      ignoreNoNameDevice      |                false                 |                 true / false                 |
| openConnectionTypeDialogFlag |                false                 |                 true / false                 |



 