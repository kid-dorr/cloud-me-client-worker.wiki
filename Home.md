Welcome to the cloud-me-client-worker wiki!

# Cloud ME worker API:

+ Assign worker to cloud
+ Get mailpass to check
+ Update checked result

## 1. Assign worker to cloud
To assign your worker to cloud, you need a **secret key**, you can find it in your dashboard:
**Endpoint:** /w/api/v1/workers/connect
**Data:** 
````
curl -d "secret=[secret-key]&id=[xxx-xxx-xxx|id-of-worker]" [domain]/w/api/v1/workers/connect
````






