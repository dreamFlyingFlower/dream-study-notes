# PDA



# YLog



* 该日志会占用系统大量空间,在PDA上无法查看



## 拨号



* 在拨号盘输入工程暗码 `*#*#83781#*#*`

- 能调出界面: 在 `DEBUG&LOG` → `YLog`,点击 START 改成 STOP 关掉,这是无 root 唯一可靠关闭方式
- 点击右上角的3个点,选择clear,清空已经占用的日志空间



## ADB



* 在无root情况下,利用数据线连接PDA,除非明确知道该目录占用了大量空间,通过`du -h /data/ylog`可查看占用空间大小,否则无法查看
* `rm -rf /data/ylog/*`: 删除整个日志映射目录,无法删除的不管
* `rm -rf /sdcard/ylog/*`: 删除实体目录
* `setprop persist.sys.ylog_enabled 0`: 设置不记录ylog,在无root情况下,该命令可能无效
* `stop ylog`: 停止ylog,但是无root时,该命令无效





