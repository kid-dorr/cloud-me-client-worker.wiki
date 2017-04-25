Welcome to the cloud-me-client-worker wiki!

# Cloud ME worker API:

+ Assign worker to cloud
+ Get mailpass to check
+ Update checked result

## 1. Assign worker to cloud
To assign your worker to cloud, you need a **secret key**, you can find it in your dashboard:
+ **Endpoint:** /w/api/v1/workers/connect
+ **Post Data:**
    * secret: [your-secret-key]
    * id: [your-id-worker]
````
curl -d "secret=[your-secret-key]&id=[xxx-xxx-xxx|your-id-worker]" https://cloud-mailpass-empire.appspot.com//w/api/v1/workers/connect
````
A response will be:
* `{"status":0, "data":"fuck you!"}` if no member has this secret
* `{"status":1}` if exist member has this secret 








