# Guide to set up sabnzbd+ in with Docker on a Synology NAS

## Introduction
This wiki will detail the installation and setup of a sabnzbd+ Docker container on a [compatible model Synology DiskStation](https://www.synology.com/en-us/dsm/applied_models).

1. Install Docker through the DSM Package Center > Utilities > Docker
1. Start Docker
1. Go the Registry tab and search for "sabnzbd"
![registry-search](http://i.imgur.com/l4MV7ufl.png)
1. Select the Docker container, then press the "Download" button to download. Downloading the container image will depend on your internet connection speed (400MB to 1000MB in size).
1. Click the "Image" tab, then select the image for your docker container and click the "Launch" button.
1. Under "General Settings" type in your container name.
1. Under "Volume" add the folders on the DiskStation host to be accessible to the Docker container.
    * choose the folder(s) on your DiskStation host, and type the "Mount path" that will be visible inside the Docker container.
    * for my set up, I chose two separate locations on the host:
          * a location to contain the config files for the sabnzbd container
          * a location for all downloads
1. Under "Port Settings", configure the Local and Container ports
    * within the sabnzbd container the defaults are already assigned 8080 and 9090 (standard and https, respective)
    * I recommend assigning a Local Port at this stage rather than leaving it as "Auto"
1. Under "Environment" we want to add a few variables:
    * variable = TZ, Value = your-time-zone
    * variable = PUID, Value = 1000
        * the Value above will be based on the user account that has read/write permissions for the mounted Volumes noted above.
        * to get this user ID value, SSH in to your DiskStation and type the command `id`, which will output both the group ID and the user ID
    * variable = PGID, Value = 100
1. Launch image
 