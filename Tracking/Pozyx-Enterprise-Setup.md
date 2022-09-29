These are notes on configuring and troubleshooting a new Pozyx Enterprise system for GEM-STEP. This assumes that you have already set up and calibrated the physical Pozyx Enterprise system, including anchors and tags.  


#### 2021-05-28 Notes

These are the settings that currently work best for me based on VERY LIMITED testing.  I'm able to get tags jitter down to almost usable levels, with a lag around half a second.

The setup:

* Enterprise system
* Developer Tags x 2
* Wearable Tags x 2
* Wearable Interactive Tags x 2


Server

Positioning Settings

* Movement: `Predictable`
* Freedom of Movement: `Strong`

![screenshot_916](uploads/a96554a4bbf3e30dca913eb4e51159c1/screenshot_916.png)

UWB Settings are default.

![screenshot_915](uploads/1c3ea93166042228727c431063b1bce0/screenshot_915.png)


Wearable Tags

The key is to change the "Aloha TODA Settings" "Update rate" to `15` hz, which matches our CharControl rate.  Everything else is default.

2021-06-01 Update: This is not shown on the screenshot, but setting Accelerometer update rate to 25Hz is also helpful.

![2021-05-28_pozyx_tag](uploads/12657b6b0685c54ec2df0305e6c1748a/2021-05-28_pozyx_tag.png)



Issues

* The server is using `TODA` because I could not get `TWR` to work.  It seems we have to modify the tags
* I could not get the "Pozyx Device Configurator" app to work with USB -- the USB driver failed to install.
* It'd be nice to see if we could tap into the accelerometer data, but I haven't figured out how to get the data into the mqtt stream yet.