# OpenSSL To Create Private Key & Public Key
****IMPORTANT NOTE：DO NOT REVEAL YOUR KEYS TO ANYONE, THEY ARE AS IMPORTANT AS YOUR PASSWORD TO ACCESS YOUR ACCOUNT. **

## OpenSSL Tool 
For Mac users，invoke‘Terminal’, then you can execute OpenSSL command. 

The official OpenSSL website offers Linux sources only, so for Windows users, you could try to download the tool [Win32OpenSSLv1.1.0h_Light](Https://slproweb.com/download/Win32OpenSSL_Light-1_1_0h.exe) (source: [https://slproweb.com/products/Win32OpenSSL.html](https://slproweb.com/products/Win32OpenSSL.html)). After download the tool, please run the installer. Suggest to install OpenSSL outside of your Windows system directory. 
To Invoke OpenSSL, just right-click on it in the Windows Explorer at its install location, for example in: C:\OpenSSL-Win64\bin\, then choose “Run as Administrator”.

<img width="483" alt="openssl-02" src="https://user-images.githubusercontent.com/9877081/42376244-f22548c0-8150-11e8-9ef3-5a0e2e76fd4c.png">

Then It will open a cmd window with the OpenSSL command prompt. Here is what to expect.

<img width="478" alt="openssl-04" src="https://user-images.githubusercontent.com/9877081/42375188-5917c7fa-814d-11e8-955e-415265ece1e3.png"> 

## Now you are ready to start creating your Private Key and Public Key with the command below. 

### Create Private Key 

mac/linux： ```openssl ecparam -name secp256k1 -genkey -noout -out privatekey.pem```

windows： ```ecparam -name secp256k1 -genkey -noout -out privatekey.pem```

### Create pk8 file (This is mandatory for Java, C#)

mac/linux： ```openssl pkcs8 -topk8 -in privatekey.pem -nocrypt -out pk8-privatekey.pem```

windows：```pkcs8 -topk8 -in privatekey.pem -nocrypt -out pk8-privatekey.pem```

### Create Public Key 

mac/linux： ```openssl ec -in privatekey.pem -pubout -out publickey.pem```

windows：```ec -in privatekey.pem -pubout -out publickey.pem```

#### Windows Sample：

1. Execute the commands above

<img width="684" alt="screen shot 2018-07-10 at 2 40 55 pm" src="https://user-images.githubusercontent.com/9877081/42493345-3ff71de8-844f-11e8-97c4-3fa5316ce5b8.png">

2. Find the 3 .pem files in the same folder as the OpenSSL tool（privatekey.pem，pk8-privatekey.pem，publickey.pem）

<img width="476" alt="screen shot 2018-07-10 at 2 42 20 pm" src="https://user-images.githubusercontent.com/9877081/42493378-6869b7fe-844f-11e8-9599-fea5efede8bd.png">

3. To view the keys file with Notepad. 

<img width="710" alt="screen shot 2018-07-10 at 2 43 34 pm" src="https://user-images.githubusercontent.com/9877081/42493432-99189870-844f-11e8-8ea8-a6cd614a6aee.png">


Return to[API Authentication](https://github.com/huobiapi/API_Docs_en/wiki/Signing_API_Requests)to get more instructions。


