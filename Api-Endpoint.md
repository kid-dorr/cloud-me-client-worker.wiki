Welcome to the cloud-me-client-worker wiki!

# Cloud ME worker API:

+ Assign worker to cloud
+ Get mailpass to check
+ Update checked result

When a member signed up to cloud, system create a secret key, you can find it in your dashboard follow the image:![](https://raw.githubusercontent.com/kid-dorr/cloud-me-client-worker/master/key.png)



## 1. Assign worker to cloud
To assign your worker to cloud, you need a **secret key**, you can find it in your dashboard:
+ **Endpoint:** /w/api/v1/workers/connect
+ **Params:**
    * secret: [your-secret-key]
    * id: [your-id-worker]
+ **Method:** POST
+ **Example:**
````
curl -d "secret=[your-secret-key]&id=[xxx-xxx-xxx|your-id-worker]" https://cloud-mailpass-empire.appspot.com//w/api/v1/workers/connect
````
* **Response:**
    * `{"status":0, "data":"fuck you!"}` if no member has this secret
    * `{"status":1}` if exist member has this secret 

## 2. Get mailpass to check
To your worker get a mailpass from cloud, you need a **secret key**, you can find it in your dashboard:
* **Endpoint:** /w/api/v1/mails/next
* **Params:**
    * secret: [your-secret-key]
* **Method:** GET
* **Example:**
````
curl https://cloud-mailpass-empire.appspot.com/w/api/v1/mails/next?secret=[your-secret-key]
````
* **Response**
    * `{"status":0}` if no member has this secret
    * if get a mail success 
````
{
    "status":1,
    "data":{
        "mail":"{\"id\":\"asdfaweawf|adfaweawfe\",\"type\":\"1\",\"mailType\":1}",
        "taskId":"66266057840669659201",
        "jobId":"1154277453622049260861493106524070"
    }
}
````

## 3. Update checked result
To your worker get a mailpass from cloud, you need a **secret key**, you can find it in your dashboard:
* **Endpoint:** /w/api/v1/results/new
* **Params:**
    * secret: [your-secret-key]
    * mailId: Id of mail pass (string)
    * jobId: Id of job (string)
    * mailType: type of mail (int 1, 2, 3)
    * type: type mailpass need check (int 1 - GODADDY, 2, 3,...)
    * result: 1 - success, 0 - failt
    * data: addtional data (string default: "") 
* **Method:** POST
* **Example:**
````
curl -d "secret=[your-secret-key]&mailId=[mail-id]&jobId=[id_job]&mailType=[type-mail]&type=[type]&result=[result]&data=[data]" https://cloud-mailpass-empire.appspot.com/w/api/v1/results/new
````

* **Response status:**
    * 200: success
    * 303: there is no worker with secret and ip
    * 304: some field data post error









