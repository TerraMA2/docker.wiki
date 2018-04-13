# Frequently Asked Questions

## Summary

* **<a href="#General">General</a>**
  * **<a href="#GENVolume01">How can I add a volume to an existing Docker container?</a>**
  * **<a href="#GENProxyServer">How can I configure TerraMA² to run behind a HTTP Server?</a>**

<a name='General'></a>
## General

<a name='GENVolume01'></a>
### How can I add a volume to an existing Docker container?

TerraMA² already contains **shared** volumes mounted through applications. In that case, just move your files into `terrama2_shared_vol` or `terrama2_data_vol` using the following commands:

```bash
# To copy files into `terrama2_data_vol`
docker cp MYFOLDER terrama2_webapp_1:/data
# To copy files into `terrama2_shared_vol`
docker cp MYFOLDER terrama2_webapp_1:/data
```

**Remember** that once copy, the data will be available in all containers where volumes are mounted.

If you really need to create a new volume, use the following commands:

```bash
nano docker-compose.yml
```

Add new value inside `volumes:` directive for each container:

```yml
  volumes:
    ... # other volumes
    - "/path/to/myvolume:/myvolume"
```

Restart TerraMA² application:

```bash
docker-compose -p terrama2 stop
docker-compose -p terrama2 up -d
```

If you use [TerraMA² GeoServer](https://hub.docker.com/r/terrama2/geoserver/), you also need to recreate `terrama2_geoserver` container with new volume in order to generate View properly. Use the following directive: 

```bash
# Stop and remove GeoServer container
docker stop terrama2_geoserver
docker rm terrama2_geoserver
# Create new GeoServer container with new volume
docker run -d \
           -v "/path/to/myvolume:/myvolume" \
           --restart unless-stopped --name terrama2_geoserver \
           -p 127.0.0.1:8081:8080 \
           -e "GEOSERVER_URL=/geoserver" \
           -e "GEOSERVER_DATA_DIR=/opt/geoserver/data_dir" \
           -v terrama2_data_vol:/data \
           -v terrama2_shared_vol:/shared-data \
           -v terrama2_geoserver_vol:/opt/geoserver/data_dir \
           -v ${PWD}/terrama2_geoserver_setenv.sh:/usr/local/tomcat/bin/setenv.sh \
           terrama2/geoserver:2.11
```
<a name='GENProxyServer'></a>
### How can I configure TerraMA² to run behind a HTTP Server?

Both TerraMA² WebApp and TerraMA² Webmonitor have config files located inside `config` folder. Change `basePath` in `terrama2_webapp.json` and `terrama2_webmonitor.json` and then restart application.