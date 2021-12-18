在U-Boot启动流程中，第一阶段的U-Boot SPL会读取镜像，从中提取出SBI和U-Boot本体，从而执行下一步操作。其中，这个镜像遵守[FIT格式](https://blog.csdn.net/rikeyone/article/details/86594196)。

```
mkimage -f sd-image.its ./target/out.img
```

直接烧录二进制到第2分区，将不能被U-Boot SPL识别和启动。