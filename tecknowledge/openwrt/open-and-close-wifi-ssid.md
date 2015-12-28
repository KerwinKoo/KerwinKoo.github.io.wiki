# openwrt 自动开启wifi ssid

修改的文件为  

    trunk/package/kernel/mac80211/files/lib/wifi/mac80211.sh， ...

```
config wifi-device  radio$devidx
        option type     mac80211
        option channel  ${channel}
        option hwmode        11${mode_11n}${mode_band}
$dev_id
$ht_capab
        # REMOVE THIS LINE TO ENABLE WIFI:
        # option disabled 1    # 开启wifi  ssid

config wifi-iface
        option device   radio$devidx
        option network  lan
        option mode     ap
        option ssid     Hello-World
        option encryption none
        option disabled 0
EOF
        devidx=$(($devidx + 1))
        done
```

第一个“#”是添加的，目的是注释掉该行，后面添加的是使能wifi，