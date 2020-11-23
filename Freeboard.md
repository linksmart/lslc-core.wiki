Freeboard ([http://freeboard.io](http://freeboard.io/)) is  _"a damn-sexy, open source real-time dashboard builder for IOT and other web mashups. A free open-source alternative to Geckoboard."_

[Device Gateway](https://docs.linksmart.eu/display/DGW/Device+Gateway)  in binary distribution is shipped with a custom fork of Freeboard, which includes the ability to load a dashboard from the server (DGW) upon the page load and also to save modified dashboard on the server (DGW) using a built-in into a DGW RESTful API (`/dashboard`).

After successful compilation of resources you can access the dashboard at the following URL (pretending you're running DGW locally)  http://localhost:8080/static/dashboard/index.html.

<!--
Example of the dashboard:

![Device Gateway Overview](https://linksmart-dev.fit.fraunhofer.de/redmine/attachments/download/3415/dgw-freeboard.png)
-->

The actual dashboard configuration is stored in the  `conf/dashboard.json`, where all configuration files are stored.  
You can modify the dashboard via its Web interface and save the changes by clicking  `Set default`  menu item below the  `Load freeboard`  &  `Save freeboard`  items.