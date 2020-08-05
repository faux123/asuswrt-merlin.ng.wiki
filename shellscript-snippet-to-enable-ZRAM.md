to enable ZRAM SWAP, add the following snippet to post-mount script under /jffs/scripts/ foler

```console
if [ -f "/sys/block/zram0/comp_algorithm" ]; then

        logger -t "post-mount" "zram block device available"
        # use lz4 for faster comp/decomp
        echo lz4 > /sys/block/zram0/comp_algorithm
        echo lz4 > /sys/block/zram1/comp_algorithm

        # allocate 48 megabytes per block (total 96M of RAM)
        echo 48M > /sys/block/zram0/disksize
        echo 48M > /sys/block/zram1/disksize

        # create the swap devices
        mkswap -L zram0 /dev/zram0
        mkswap -L zram1 /dev/zram1

        # enable compressed RAM swap
        swapon /dev/zram0
        swapon /dev/zram1
        logger -t "post-mount" "added zram swap"
fi

#yes, max swappiness to take advantage of RAM based swap
echo 100 > /proc/sys/vm/swappiness #set swappiness to 100
```