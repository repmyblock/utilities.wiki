Welcome to the utilities wiki!

Command to use to compress the VMWare
<PRE>$ VBoxManage modifymedium disk ./RepMyBlock-disk001.vdi --compact</PRE>


When building the Developement OSI Disk from the RepmyblockPrepDisk system
<PRE>
VBoxManage modifymedium disk RepMyBlock\ Prep\ Machine/RepMyBlock-v2.0.vdi --compact
cp RepMyBlock\ Prep\ Machine/RepMyBlock-v2.0.vdi RepMyBlock/RepMyBlock.vdi
VBoxManage internalcommands sethduuid RepMyBlock/RepMyBlock.vdi
</PRE>