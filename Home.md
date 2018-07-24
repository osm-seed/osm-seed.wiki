Welcome to the osm-seed wiki!

Here you will find some complementary guides on how to configure your osm-seed instance. These functionalities a are based on the [openstreetmap-website - CONFIGURE.md](https://github.com/openstreetmap/openstreetmap-website/blob/master/CONFIGURE.md)

## Giving Administrator/Moderator Permissions on the container

From: https://github.com/openstreetmap/openstreetmap-website/blob/master/CONFIGURE.md#giving-administratormoderator-permissions

### Access to the local docker container:

```
  $ docker ps
  $ docker exec -it osm-seed_web_1 bash
```



### Access to the local kubernetes cluster:

```
  $ gcloud container clusters get-credentials <cluster name>
  $ kubectl get pods
  $ kubectl exec -it <web container name> -- /bin/bash
  $ kubectl exec -it shell-demo -- /bin/bash
```


