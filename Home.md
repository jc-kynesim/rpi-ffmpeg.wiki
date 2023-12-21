Welcome to the rpi-ffmpeg wiki!

I'm about to create a bunch of new branches:

test/x.y.z/main - replaces test/x.y.z/rpi_main & dev/x.y.z/rpi_import_1
These will be my main, should be working but testing may be light,
branches.  By and large commits on one should be replicated on the
others - there may be some delays. These will be based off ffmpeg nx.y.z
tags.

release/x.y/main - test/x.y.z/main (where z is highest current number)
merged with ffmpegs release/x.y branch. I don't promise to keep this
completely up to date but I should update it from both ffmpeg & test/*
when I create a new stable tag.

dev/x.y.z/... Dev branches, normally branched off test/x.y.z/main- on github
for backup or other sharing - do not use unless asked

There will be stable/x.x.y/rpi_N tags added to test/x.x.y/main where I
create a patchset to send to pi (I currently tag them
pi/x.x.y/rpi_N). N is a number that incs every time I do this. I can, if
you like, when I do this create tags with the same N across all current
branches that I believe are at the same point.

Inevitably test/* branches will fall out of maintenance after some time
and it seems a bad idea to rename or delete them. I'll keep the list of
maintained ones here. Currently maintained branches are:

* test/4.3.6/main
* test/4.4.1/main
* test/5.1.4/main
