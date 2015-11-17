# MODAClouds integrated platform wiki

## MODAClouds mOSAIC image

### Creating an instance

* start a VM based on the latest mOS image;  (on IeAT's Eucalyptus it is called `modaclouds-mos-4.1-001` and has the ID `emi-ccf24c14`;)  I use the following command to launch such a VM, please update accordingly (the security group should not allow UDP communication except within the same security group, and no other mOS-based VM should be running inside):

```
    euca-run-instances \
        --instance-type m2.xlarge \
        --instance-count 1 \
        --group '<security group>' \
        --key '<ssh-key>' \
        --user-data '#!cluster:modaclouds-sandbox-<random-token>:modaclouds-platform-packages' \
        --addressing public \
        --instance-initiated-shutdown-behavior terminate \
        --url https://cloud.info.uvt.ro:8773/services/Eucalyptus \
        --access-key-id '<access-key>' \
        --secret-key '<secret-key>' \
        -- emi-ccf24c14
```

* alternatively start a VM by hand and install the `modaclouds-platform-core`, after which manually run `/opt/modaclouds-platform-core-.../cmd/bootstrap`;  (the previous step does all this in one go;)

To have the modaclouds packages installed and the mosaic UI running, you have to pass the user string data: 
`#!cluster:modaclouds-sandbox-<random-token>:modaclouds-platform-core`

If not, you should start the platform as such:

* SSH into the VM as the `mos-operator` user;  (the SSH key is already configured;)
* run `sudo zypper install modaclouds-platform-core`;
* run `mos-packages execute modaclouds-platform-core bootstrap`;

### Launch MODAClouds services

* Open the platform web UI at `http://<public-ip>:31810/` and start the services in the following order;  (after each start check the log, or `log (raw)` to see if it failed or not, refresh a few times as the log doesn't refresh automatically):

  * object store
  * RabbitMQ
  * MySQL
  * Fuseki
  * history DB
  * metric explorer
  * LB controller
  * DDA (Tower4Clouds data analyzer)
  * monitoring manager (T4C manager)
  * SDA Weka
  * SDA Matlab
  * Models@RunTime
  * SLA-core
  * LB reasoner

In order to automate the deployment of all the services, you can also click `Launch` in the run-time GUI and paste the JSON found at the following link:

    http://data.volution.ro/modaclouds/90d198ef7431bca94c253f96d042f41b/modaclouds-launch-descriptor--01.json


Alternatively you can automate that from the command line with the following command:

```
curl \
        -X GET \
        -f \
        -s \
    -- 'http://data.volution.ro/modaclouds/90d198ef7431bca94c253f96d042f41b/modaclouds-launch-descriptor--01.json' \
| curl \
        -X POST \
        -H 'Content-Type: application/json' \
        --data-binary @- \
        -s \
    -- 'http://euca-???.eucalyptus.cloud.ieat.ro:31808/v1/processes/create'
```