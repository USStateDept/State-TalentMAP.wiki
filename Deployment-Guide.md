# Deployment Guide

## Application Architecture

## Server Configuration

### Database Server

### Application Server

#### Apache
ProxyPass is used to relay requests from Apache to the Node application running in the background.  Below is a sample configuration.
```
<VirtualHost *:80>
 ServerName www.application-server.gov
 DocumentRoot /var/www/html
 ProxyRequests Off

 <Proxy *>
  Order deny,allow
  Allow from all
 </Proxy>

 <Location /talentmap/>
  ProxyPass http://localhost:3000/talentmap/
  ProxyPassReverse http://localhost:3000/talentmap/
 </Location>
</VirtualHost>
```

## Application Deployment

### API

### UI

## Application Configuration

### API

### UI

#### Environment Variables

The UI application requires the configuration of a multiple environment variables.  These variables include:

* PUBLIC_URL - the root directory under which the application runs
* STATIC_PATH - the path to static assets - css, js, images, etc
* SAML configuration - necessary configuration to connect to SAML-based authentication
* Proxies - proxy HTTP routes for external services

An updated, running list is available [here](https://github.com/18F/State-TalentMAP/blob/dev/EXAMPLE_setup_environment.sh)
