# Running BlueBubbles inside a Docker image on Linux or Windows

BlueBubbles runs fine inside a Docker image. The [Docker-OSX](https://github.com/sickcodes/Docker-OSX) image by Sickcodes has all the materials you need to get going.

## Step 0 - install Docker if you haven't already

www.docker.com

## Step 1 - setup VM support in your server

Follow the directions here to add the right support: https://github.com/sickcodes/Docker-OSX#initial-setup
At the end you should be able to type `kvm-ok` and see back
```
INFO: /dev/kvm exists
KVM acceleration can be used
```

## Step 2 - pull the repo

Run: ```git pull https://github.com/sickcodes/Docker-OSX.git```
Then ```cd Docker-OSX``` to get in the right folder.

## Step 3 - generate serials

inside the Docker-OSX folder run ```cd custom``` then run the generator for one serial ```sudo ./generate-unique-machine-values.sh --count 1 --plists --bootdisks --envs``` (note must be run as sudo for the boot disk to be generated.) 

copy all the serial numbers and IDs listed there. they are also in a CSV file.

## Step 4 - prepare to launch

With the new files, copy as follows while in the custom folder ```cp *.plist .. && cp *.qcow2 ..```. This moves them to the main folder.

## Step 5 - run for the first time with the right variables

Go back to main directory ```cd ..`` and from there create a script to execute the initial docker pull. This will run about 10 mins and take 50gb of space.
```
sudo docker run \
--device /dev/kvm \
--device /dev/snd \
-p 0.0.0.0:8888:5999 \
-p 0.0.0.0:1234:1234 \
-p 0.0.0.0:50922:10022 \
    -e RAM=8 \
    -e ADDITIONAL_PORTS='hostfwd=tcp::1234-:1234' \
    -e TERMS_OF_USE=i_agree \
    -e DEVICE_MODEL="iMacPro1,1" \
    -e SERIAL="INSERT HERE" \
    -e BOARD_SERIAL="INSERT HERE" \
    -e UUID="INSERT HERE" \
    -e MAC_ADDRESS="INSERT HERE" \
    -e OSX_COMMANDS='ioreg -l | grep IOPlatformSerialNumber' \
-d --privileged \
bluebubbles
```

This generates the future bluebubbles image and runs it.

## (to be continued) Connect via VNC and install OSX

Install RealVNC or similar. Note the docker run command shows a VNC password. Save that. Open your VNC and connect to port 8888 on the machine you're at.
Follow the directions to install OSX (deleting and reformatting the partition inside the disk utility). Login to iMessage. Install Bluebubbles. Run the dd command as noted on the Docker-OSX page to create free space. Reboot OSX. 

## export the img file

Follow the Docker OSX instructions to extract your img file

## Prepare new naked image

In the main Docker-OSX folder, cd into vnc-version and look at the Dockerfile.nakedvnc and run ```sudo docker build -t docker-osx:naked -f Dockerfile.naked .```
This creates the image for docker-osx.naked. Note the VNC password changes here.

## Run final version

cd back to the main folder Docker-OSX. You should be ready to go now. This will start the server and BlueBubbles on port 1234.
```
sudo docker run \
--restart=always \
--device /dev/kvm \
--device /dev/snd \
-p 0.0.0.0:8888:5999 \
-p 0.0.0.0:1234:1234 \
-p 0.0.0.0:50922:10022 \
-v "$(pwd)/osx.img:/image" \
    -e RAM=8 \
    -e NOPICKER=true \
    -e ADDITIONAL_PORTS='hostfwd=tcp::1234-:1234' \
    -e TERMS_OF_USE=i_agree \
    -e DEVICE_MODEL="SAME AS BEFORE" \
    -e SERIAL="SAME AS BEFORE" \
    -e BOARD_SERIAL="SAME AS BEFORE" \
    -e UUID="SAME AS BEFORE" \
    -e MAC_ADDRESS="SAME AS BEFORE" \
    -e OSX_COMMANDS='ioreg -l | grep IOPlatformSerialNumber' \
-d --privileged \
docker-osx:nakedvnc




