# Running integration tests

## Oracle 

1. Go to the docker store on https://hub.docker.com/, and look up "Oracle Database Enterprise Edition"
1. Read the terms and conditions, and click through all the "I Accept" checkboxes
1. Pull down the image locally, e.g.
```
docker pull store/oracle/database-enterprise:12.2.0.1
```

4. Login to the docker store from your command line (I didn't need to do this step)
1. Run the Oracle database server, exposing its ports with the `-P` parameter:
```
docker run -d -it --name oracle-roundhouse -P store/oracle/database-enterprise:12.2.0.1
```
6. You can view the exposed ports using the `docker ports` command:
```
$ docker port oracle-roundhouse
5500/tcp -> 0.0.0.0:32768
1521/tcp -> 0.0.0.0:32769
$
```

7. Set the environment variable `TNS_ADMIN` to a folder of your choice, e.g. your home directory, and create a file named `tnsnames.ora` in that folder.
1. Use the host IP addresses as listed by `docker port` above, in my example, `32769`, to create the content of the file.
Example content:
```
ORCLCDB=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=127.0.0.1)(PORT=32769))
    (CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=ORCLCDB.localdomain)))
ORCLPDB1=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=127.0.0.1)(PORT=32769))
    (CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=ORCLPDB1.localdomain)))
```

