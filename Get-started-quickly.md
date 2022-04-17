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



 