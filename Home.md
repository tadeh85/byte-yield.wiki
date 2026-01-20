# Welcome to the byte-yield wiki!

## Configuration for each App

### Honeygain
Just needed to configure username/mail and password on .env file.
- HONEYGAIN_EMAIL: your mail.
- HONEYGAIN_PASSWORD: your password.
- HONEYGAIN_DEVICE: random name to identify the node.

### Bitping
Just needed to configure username/mail and password on .env file.
- BITPING_EMAIL: your mail.
- BITPING_PASSWORD: your password.
- BITPING_DATA_PATH: can leave it at what it is.

### Repocket
Needed to configure username/mail and the api key from [here](https://repocket.com/dashboard/share-internet).

- RP_EMAIL: your mail.
- RP_API_KEY: your api key.

<img width="965" height="502" alt="image" src="https://github.com/user-attachments/assets/32b0c2de-c640-4492-b6f5-672c94b343b1" />

### PacketShare
Just needed to configure username/mail and password on .env file.
- PS_USER: your mail.
- PS_PASS: your password.

### Traffmonetizer
Needed to configure the token from [here](https://app.traffmonetizer.com/dashboard).

- TRAFFMONETIZER_TOKEN: your token
<img width="916" height="456" alt="image" src="https://github.com/user-attachments/assets/aed53732-9c65-435f-8d14-f15223a5841c" />

### Pawns.app
Just needed to configure username/mail and password on .env file.

- PAWNS_EMAIL: your mail.
- PAWNS_PASSWORD: your password.
- PAWNS_DEVICE_NAME: random name to identify the node.
- PAWNS_DEVICE_ID: random name to identify the device.

### Earnapp
This is the most tricky one. You need to create a `UUID`.
To do so you run this command:

```bash
echo -n sdk-node- && head -c 1024 /dev/urandom | md5sum | tr -d ' -'
```

And put that output into the variable (it should be something like `sdk-node-xxxxxxx` 

- EARNAPP_UUID: the output of the command above.