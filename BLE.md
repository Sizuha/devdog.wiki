Bluetooth Low Energy

## Peripheral / Central
- Peripheral: サービスを提供する側。基本的にここからデータを発信する。
  - Characteristic: Peripheralの中のサービス区分。実際、これと送・受信することになる。
- Central: Peripheralをスキャンする側。複数のPeripheralと接続可能。

## Peripheral側の実装
### Android

#### セットアップ
```java
mBluetoothManager = (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
mBluetoothAdapter = mBluetoothManager.getAdapter();
setupGattServer();

private void setupGattServer() {
    if (ActivityCompat.checkSelfPermission(this, Manifest.permission.BLUETOOTH_CONNECT) != PackageManager.PERMISSION_GRANTED) {
        return;
    }
    if (mBluetoothGattServer != null) {
        mBluetoothGattServer.close();
    }
    mBluetoothGattServer = mBluetoothManager.openGattServer(this, gattServerCallback);

    BluetoothGattService service = new BluetoothGattService(SERVICE_UUID, BluetoothGattService.SERVICE_TYPE_PRIMARY);

    // Characteristicの登録
    BluetoothGattCharacteristic characteristic = new BluetoothGattCharacteristic(
            CHARACTERISTIC_UUID,
            BluetoothGattCharacteristic.PROPERTY_READ | BluetoothGattCharacteristic.PROPERTY_WRITE,
            BluetoothGattCharacteristic.PERMISSION_READ | BluetoothGattCharacteristic.PERMISSION_WRITE
    );
    service.addCharacteristic(characteristic);
    mBluetoothGattServer.addService(service);
}

private final BluetoothGattServerCallback gattServerCallback = new BluetoothGattServerCallback() {
    @SuppressLint("MissingPermission")
    @Override
    public void onConnectionStateChange(BluetoothDevice device, int status, int newState) {
        if (newState == BluetoothProfile.STATE_CONNECTED) {
            mDevice = device;
            mBluetoothGattServer.connect(mDevice, false);
            // 接続確立時にアドバタイズを停止
            stopAdvertising();

        } else if (newState == BluetoothProfile.STATE_DISCONNECTED) {
            //セントラルからの切断
        }
    }

    @Override
    public void onCharacteristicReadRequest(BluetoothDevice device, int requestId, int offset, BluetoothGattCharacteristic characteristic) {
        // CentralからのREAD_REQ

        if (!CHARACTERISTIC_UUID.equals(characteristic.getUuid()) ||
            ActivityCompat.checkSelfPermission(getApplicationContext(), Manifest.permission.BLUETOOTH_CONNECT) != PackageManager.PERMISSION_GRANTED
        ) {
            return;
        }

        String responseData = null;
        // TODO 返信するデータを作成

        if (responseData != null) {
            mBluetoothGattServer.sendResponse(device, requestId, BluetoothGatt.GATT_SUCCESS, offset, partBytes);
        } else {
            mBluetoothGattServer.sendResponse(device, requestId, BluetoothGatt.GATT_SUCCESS, 0, null);
        }
    }

    @Override
    public void onCharacteristicWriteRequest(BluetoothDevice device, int requestId, BluetoothGattCharacteristic characteristic, boolean preparedWrite, boolean responseNeeded, int offset, byte[] value) {
        // CentralからのWRITE

        if (CHARACTERISTIC_UUID.equals(characteristic.getUuid())) {
            return;
        }
        if (value == null) {
            return;
        }

        final String receivedData = new String(value);

        if (responseNeeded) {
            int responseStatus = BluetoothGatt.GATT_SUCCESS;

            if (ActivityCompat.checkSelfPermission(getApplicationContext(), Manifest.permission.BLUETOOTH_CONNECT) != PackageManager.PERMISSION_GRANTED) {
                return;
            }
            mBluetoothGattServer.sendResponse(device, requestId, responseStatus, 0, null);
        }
    }
};
```

#### Advertising
Peripheralが発信する信号、Centralがこの信号を拾う

```java
if (mBluetoothAdapter.isMultipleAdvertisementSupported()) {
    stopAdvertising();
    startAdvertising();
}


private void startAdvertising() {
    if (isAdvertising) {
        // Advertising is already in progress
        return;
    }

    final byte[] serviceData = new byte[] { /* TODO アドバタイズ用のデータ作成 */ };

    advertiser = mBluetoothAdapter.getBluetoothLeAdvertiser();
    AdvertiseSettings settings = new AdvertiseSettings.Builder()
            .setAdvertiseMode(AdvertiseSettings.ADVERTISE_MODE_BALANCED)
            .setConnectable(true)
            .setTimeout(0)
            .setTxPowerLevel(AdvertiseSettings.ADVERTISE_TX_POWER_HIGH)
            .build();

    // Advertise Packetに入れる情報をセット（31bytes内で）
    // Central側はScanでこの情報を取得する
    final AdvertiseData data = new AdvertiseData.Builder()
            .setIncludeDeviceName(false)
            //.addServiceUuid(new ParcelUuid(SERVICE_UUID))
            .addServiceData(new ParcelUuid(SERVICE_DATA_UUID), serviceData)
            .build();

    if (ActivityCompat.checkSelfPermission(this, Manifest.permission.BLUETOOTH_ADVERTISE) != PackageManager.PERMISSION_GRANTED) {
        return;
    }

    // スキャン応答用のデータ（Option）
    byte[] scanRspData = "123456789012345678901234567".getBytes(StandardCharsets.UTF_8);
    final AdvertiseData scanRsp = new AdvertiseData.Builder()
            .setIncludeDeviceName(false)
            .addServiceData(new ParcelUuid(SERVICE_DATA_UUID_FOR_SCAN_RSP), scanRspData)
            .build();

    isAdvertising = true;
    //advertiser.startAdvertising(settings, data, advertiseCallback); // スキャン応答なし
    advertiser.startAdvertising(settings, data, scanRsp, advertiseCallback);
}

private void stopAdvertising() {
    Log.i(TAG, "stopAdvertising");

    if (!isAdvertising || advertiser == null) {
        return;
    }

    isAdvertising = false;
    if (ActivityCompat.checkSelfPermission(this, Manifest.permission.BLUETOOTH_ADVERTISE) == PackageManager.PERMISSION_GRANTED) {
        advertiser.stopAdvertising(advertiseCallback);
    }
}

private final AdvertiseCallback advertiseCallback = new AdvertiseCallback() {
    @Override
    public void onStartSuccess(AdvertiseSettings settingsInEffect) {}

    @Override
    public void onStartFailure(int errorCode) {
        switch (errorCode) {
            case AdvertiseCallback.ADVERTISE_FAILED_DATA_TOO_LARGE:
                Log.e(TAG, "ADVERTISE_FAILED_DATA_TOO_LARGE");
                break;
            case AdvertiseCallback.ADVERTISE_FAILED_TOO_MANY_ADVERTISERS:
                Log.e(TAG, "ADVERTISE_FAILED_TOO_MANY_ADVERTISERS");
                break;
            case AdvertiseCallback.ADVERTISE_FAILED_ALREADY_STARTED:
                Log.e(TAG, "ADVERTISE_FAILED_ALREADY_STARTED");
                break;
            case AdvertiseCallback.ADVERTISE_FAILED_INTERNAL_ERROR:
                Log.e(TAG, "ADVERTISE_FAILED_INTERNAL_ERROR");
                break;
            case AdvertiseCallback.ADVERTISE_FAILED_FEATURE_UNSUPPORTED:
                Log.e(TAG, "ADVERTISE_FAILED_FEATURE_UNSUPPORTED");
                break;

            default: break;
        }
    }
};
```

## Central側の実装
### Android
```java

```
