# Setting up a MinIO client
Start an instance with Ubuntu, run `sudo apt update` and `sudo apt upgrade` and reboot the machine.  
Install the MinIO client as described on their [page](https://min.io/docs/minio/linux/reference/minio-mc.html)
and set the alias for the S3 source bucket and the S3 target bucket as described [here](https://min.io/docs/minio/linux/reference/minio-mc.html#create-an-alias-for-the-s3-compatible-service).  
Create a log file for MinIO where the ubuntu user has read and write permissions, e.g. at `/home/ubuntu/minio/minio.log`.  
Next, create a crontab with `crontab -e` and add:
```shell
*/15 * * * * /usr/bin/flock -n /tmp/mc.lock -c "/usr/bin/date >> /PATH/TO/YOUR/minio.log 2>&1; /PATH/TO/CLIENT/EXECUTABLE/mc mirror --quiet --remove --overwrite ALIAS-SOURCE/SOURCE_BUCKET_NAME ALIAS_TARGET/TARGET_BUCKET_NAME >> /PATH/TO/YOUR/minio.log 2>&1"
```

Now MinIO tries every 15 minutes the mirroring from the S3 source bucket to the S3 target bucket.
