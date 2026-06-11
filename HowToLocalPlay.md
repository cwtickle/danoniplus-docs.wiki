**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/HowToLocalPlay)** 

| [< Types and Functions of Keymodes](./AboutKeyMode) | **How to set up and play on a local server** || [How to make chart overview >](./HowtoMake) |

# How to set up and play on a local server
- Dancing Onigiri "CW Edition" can be played by opening files directly.
However, we recommend that you set up a local server if possible, because of the advantage that can use the Web Audio API with low latency.
- See [Audio Specification](Audio) for the differences in the way audio is played in different environments.
- Also, to enable [imgType](dos-h0082-imgType), which changes the arrow image locally, you need to set up a local server as described here.

## How to setup
- 1-3 are only for the first time. From next time onward, just do from 4.

### 1. Download Xampp
https://www.apachefriends.org/

### 2. Install Xampp
<details>
<summary>Click here for more information.</summary>

![81-0xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-0xampp.png)  
![81-1xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-1xampp.png)  
![81-2xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-2xampp.png)  
![81-3xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-3xampp.png)  
![81-4xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-4xampp.png)  
![81-5xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-5xampp.png)  
![81-6xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-6xampp.png)  
![81-7xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-7xampp.png)  
![81-8xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-8xampp.png)  
![81-9xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-9xampp.png)  
</details>

### 3. Configuring Xampp (Apache)
- From the Config menu, click "httpd.conf".

![81-10xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-10xampp.png)  

- In Windows, it is convenient to "pin" the file so that it can be started immediately next time.

![81-11xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-11xampp.png)

- Set the DocumentRoot and Directory values to the directory where you are creating the Dancing Onigiri.  
If you have already installed Xampp and do not want to change the Directory, see [here](HowToLocalPlay#additional-information).

- Example) C:/danoniplus

![81-12xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-12xampp.png)  

### 4. Start Apache
- Press the "Start" button to start Apache.

![81-13xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-13xampp.png)

### 5. Start your browser and make sure that danoni starts up
For example, if you want to check the file located at `C:\danoniplus\danoni\danoni1.html`, just access `http://localhost/danoni/danoni1.html`.

![81-14xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-14xampp.png)

- When replacing "danoni_main.js", the cache may still be present.
Please do a super reload (Ctrl + F5) or place the .htaccess file in the directory specified in the DocumentRoot.
The contents of the file should be described as follows.
```
FileEtag None
RequestHeader unset If-Modified-Since
Header set Cache-Control no-store
```

- To exit, press the "Stop" button on Apache.

![81-13xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-13xampp.png)

## Additional information
### 1. How to configure Xampp (Apache) without changing DocumentRoot (in Windows)
- Use symbolic links.  
If your root directory is `C:\danoniplus`, specify the following at the command prompt or in PowerShell (on the administrator).
```Batchfile
mklink /D C:\danoniplus C:\xampp\apache\htdocs\danoniplus
```
\* It is assumed that the document root exists at C:\xampp\apache\htdocs (Xampp default).

- This allows access to the Dancing Onigiri directory by accessing `http://localhost/danoniplus/` without modifying httpd.conf.

### 2. What to do if Xampp (Apache) fails to start
- Apache uses port 80, but other applications (such as Skype) Other applications (such as Skype) may already be using port 80.
- This can be resolved by changing the port on the Skype side, as shown in the link below.  
https://web-generalist.com/skype-port-off/

- If for some reason you cannot change the port for another application, change the port on the Xampp (Apache) side.
Open Xampp and click Config -> httpd.conf. 

![81-10xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/81-10xampp.png) 

- Find the place where it says "Listen 80" as shown below, change the "80" to another number (e.g., 10000) and save it.

![82-2xampp](https://github.com/cwtickle/danoniplus/wiki/wiki/82-2xampp.png) 

- Return to Xampp and start Apache.
Note that if you change the Listen number to 10000, the access point will be `http://localhost:10000/`.  
(If you change the Listen number, you need to change this 10000 part.)

| [< Types and Functions of Keymodes](./AboutKeyMode) | **How to set up and play on a local server** || [How to make chart overview >](./HowtoMake) |
