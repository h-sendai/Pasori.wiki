# マニュアル、解説ページ

- nfcpy doc: https://nfcpy.readthedocs.io/en/latest/index.html

- example https://qiita.com/ihgs/items/34eefd8d01c570e92984

# rootユーザー以外も使えるようにする

/etc/udev/rules.d/nfcdev.rules　を以下のように書くと、plugdevグループに所属しているユーザーはroot権限なしに使えるようになる。

    # /etc/udev/rules.d/nfcdev.rules
    SUBSYSTEM=="usb", ACTION=="add", ATTRS{idVendor}=="054c", ATTRS{idProduct}=="06c3", GROUP="plugdev"
