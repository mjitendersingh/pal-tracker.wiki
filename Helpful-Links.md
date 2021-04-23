If you get to the Auto Scaling lab, step 1 will tell you to download and install the plugin.  The link to the instructions is broken at the moment - you can install the plugin with the following steps on your remote desktop:
cd ~/Downloads
wget https://github.com/billkable/patch-cnd-remote-desktop/raw/main/autoscaler-for-pcf-cliplugin-linux64-binary-2.0.233
cf install-plugin autoscaler-for-pcf-cliplugin-linux64-binary-2.0.233 -f
cd ~/workspace/pal-tracker

https://palexternal.slack.com/files/U01P22MGNNB/F01V2JVB5GC/tas-arch.pdf