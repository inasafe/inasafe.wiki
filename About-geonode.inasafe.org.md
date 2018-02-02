# Uploading Big Layer

Layers with very big size (>100MB) will most likely unable to be uploaded using GeoNode Upload Form. It is best to sync the file first to the server and then upload it using management command.

Steps for doing that:

1. Update/Create BtSync keys for file drop

User in general needs to generate a private read and write btsync key themselves for a folder they wanted to sync into the server. Once a sync folder is created, copy the Read Only key.

2. Assign Read Only Key to btsync service

The Read Only Key needs to be used in `file-drop` services in rancher. Access the relevant environment in rancher. For example, go to http://rancher.kartoza.com:8080/ and select `geonode.inasafe.org` environment. Click Upgrade `file-drop` services. You will be brought up into an upgrade page. Fill in `SECRET` environment value with your BtSync Read Only Key value. Then Click upgrade. Click Finish Upgrade after the services successfully upgraded.

3. Copy your files in your BtSync folders

Copy all your necessary files into your BtSync folders and wait for all of them to sync. To know that it was synced with the server, look for green checkmark for `geonode.inasafe.org` device in your BtSync UI.

4. Run management command to upload layers

Run shell inside `django` service in rancher. You will be brought up inside the shell in `/usr/src/app` working directory. Execute this command:

```
python manage.py importlayers --overwrite /usr/layer-drop/<your layer name>
```

This command will overwrite layer mentioned, if it is already uploaded before.
Tips: You could also import an entire directory, like `/usr/layer-drop` it will process any layer in that path.

5. Perform necessary tasks for the layers

Layers uploaded with importlayers will default as being uploaded by admin user. You can change the owner if you want to.







