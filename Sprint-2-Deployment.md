# Sprint 2 Deployment

## How To Run Test Environment
### Requirements
1. [Zephyr Environment](https://docs.zephyrproject.org/latest/getting_started/index.html)
2. [Zephyr Net Tools](https://github.com/zephyrproject-rtos/net-tools)
3. Linux Host

### Getting Zephyr Net-Tools
````
git clone https://github.com/zephyrproject-rtos/net-tools
cd net-tools
make
````

### Setting Up QEMU with Net-Tools
Open 3 terminals


#### Terminal 1
  ````./loop-socat.sh````
  
#### Terminal 2  
  ````sudo ./loop-slip-tap.sh````
  
####  Terminal 3
1. Go to your zephyr directory and run  
      ````source zephyr-env.sh````
      
2. From the zephyr directory go to samples/net/lwm2m_client  
  ````cd samples/net/lwm2m_client````
  
6. Build the lwm2m_client sample  
  ````west build -b qemu_x86````

7.Run the lwm2m_client sample
  ````west build -t run````
  
**NOTE: This set up will work for other applications as well just change samples/net/lwm2m_client to app directory

### Running Leashan Server
Go to the Server Folder and run
````
java -jar ./leshan-server-demo.jar
````

To check that it is running properly go to http://localhost:8080

## Viewing Current Build
Make sure that the test environment is working.

In terminal 3 go to the desired device directory inside the Devices folder.
Then run ````west build -t run````

Once the board is running go to http://localhost:8080 to make sure it is connected.

After the board is connected to the server go to http://localhost/mytest.html to view our very basic UI that will be updated for the next sprint.

**Note: We are only able to connect 1 device at a time to the server and are running the demo web app due to networking issues with the time constrant. This should be fixed by the end of sprint 2.