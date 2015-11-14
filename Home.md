# MODAClouds integrated platform wiki

## MODAClouds mOSAIC image

In order to test the system, please do the following:

* start a VM based on the latest mOS image;  (on IeAT's Eucalyptus it is called `modaclouds-mos-4.1-001` and has the ID `emi-ccf24c14`;)  I use the following command to launch such a VM, please update accordingly (the security group should not allow UDP communication except within the same security group, and no other mOS-based VM should be running inside):

```
    euca-run-instances \
        --instance-type m2.xlarge \
        --instance-count 1 \
        --group '<security group>' \
        --key '<ssh-key>' \
        --user-data
'#!cluster:modaclouds-sandbox-<random-token>:modaclouds-platform-packages'
\
        --addressing public \
        --instance-initiated-shutdown-behavior terminate \
        --url https://cloud.info.uvt.ro:8773/services/Eucalyptus \
        --access-key-id '<access-key>' \
        --secret-key '<secret-key>' \
        -- emi-ccf24c14
```

* alternatively start a VM by hand and install the `modaclouds-platform-core`, after which manually run `/opt/modaclouds-platform-core-.../cmd/bootstrap`;  (the previous step does all this in one go;)

* then open the platform web UI at `http://<public-ip>:31810/` and start the services in the following order;  (after each start check the log, or `log (raw)` to see if it failed or not, refresh a few times as the log doesn't refresh automatically):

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


You should start the platform as such:
* SSH into the VM as the `mos-operator` user;  (the SSH key is already
configured;)
* run `mos-packages execute modaclouds-platform-core bootstrap`;
