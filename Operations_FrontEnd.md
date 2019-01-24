# Front End

The Front End, or UI, or the TalentMAP application is a React application, served via a NodeJs backend running as an Apache process.

## Configuration



## Service

It is possible to run the Node server application as a SystemD process, which is consistent with other prcoesses the application requires, such as Apache.  This allows the process to be stopped and started with ease, as well as a straightforward status command.  The service definition is based of this [example](https://expressjs.com/en/advanced/pm.html#systemd).

The environment variables required by the server are defined inside the SystemD service definition.

### Enable service

```.sh
systemctl enable talentmap.service
```

### Start service

```.sh
systemctl start talentmap.service
```

### Stop service

```.sh
systemctl stop talentmap.service
```

### Restart service

```.sh
systemctl restart talentmap.service
```

### Check status of service service

```.sh
systemctl status talentmap.service