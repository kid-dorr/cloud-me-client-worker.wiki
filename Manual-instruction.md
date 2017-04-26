# Manual instruction
To use Cloud ME client worker to earn credit, you need download worker to local machine and run. Follow these steps:
* Download Worker
* Install Pre-requisites
* Run worker

## Download worker
There are 2 options to download your worker from cloud:
* Download from your dashboard:
    * Go to your dashboard site
    * Click button download, a worker.zip file will be downloaded.
![](https://raw.githubusercontent.com/kid-dorr/cloud-me-client-worker/master/img/worker.png)
* Download worker by command line:
    * You need your **secret key** to download
    * Example:
```
curl http://cloud-mailpass-empire.appspot.com/workers/download?sk=[your-secret-key]
```

## Install Pre-requistites
To run worker in your machines, you need install Java to your machines. Version of java is 7 or 8. You can download java from [here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

## Run worker
After install pre-requistites, please excuse follow these steps to run your worker:
* Unzip downloaded file **worker.zip**
* Open command line and run command `java -jar worker.jar`
![](https://raw.githubusercontent.com/kid-dorr/cloud-me-client-worker/master/img/cmd.png)