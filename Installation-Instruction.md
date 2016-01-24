# Installation Instruction

In order to install this quick start, you should have a basic understanding of creating Open Shift packages. It's assumed that you have a good knowledge in [Creating Applications](https://developers.openshift.com/en/managing-creating-applications.html).

In this installation guide we will also assume that you have installed the [OpenShift client tools](https://developers.openshift.com/en/getting-started-overview.html).

## Installation Steps

**Note:** I am using **_testme_** as the test application name.

* In the application add the Nginx Cartridge.
```
rhc create-app testme http://cartreflect-claytondev.rhcloud.com/github/boekkooi/openshift-cartridge-nginx
```
* Add the PHP cartridge to the application.
```
rhc cartridge add -a testme http://cartreflect-claytondev.rhcloud.com/github/boekkooi/openshift-cartridge-php
```
* Since we are dealing with Drupal, we should install other necessary cartridges as well.
  * Install MySQL. 
  ```
  rhc cartridge add -a testme mysql-5.5
  ```
  * Install CRON Service. 
  ```
  rhc cartridge add -a testme cron-1.4
  ```
  * If needed then install PHPMyAdmin as well. 
  ```
  rhc cartridge add -a testme phpmyadmin-4
  ```
* At this moment, the application should be cloned itself into your local machine. But if it doesn't then clone the application with `rhc clone testme`.
* Into the application directory, add the quick start package.
```
git remote add upstream -m 1.0 https://github.com/aneek/nginx-php-drupal8-quickstart.git
git pull -s recursive -X theirs upstream 1.0
```
* Open the `deploy.config.yml` under `.openshift` directory. Edit the file as per your need. _Note_ this file stores the required informations required during the deploy process of Drupal 8.
* Add the changes to git, commit and push. This will start a fresh installation of Drupal 8.

## Re-installation or Fresh Install
Once a fresh Drupal is installed, you can again initiate the fresh installation by deleting some directories and files.
* Delete the current downloaded Drupal Directory. `rm -rf ${OPENSHIFT_DATA_DIR}downloads/current`
* Delete the _sites_ directory. `chmod -R u+w ${OPENSHIFT_DATA_DIR}sites && rm -rf ${OPENSHIFT_DATA_DIR}sites`

## After Installation
Once all the steps are complete, you should be able to access the site with the domain name that you have for the application. The admin username and password is mentioned in `deploy.config.yml` under `.openshift` directory. As mentioned earlier, this file stores a few information that is needed while installing the site.
