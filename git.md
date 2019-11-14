**1. git大小写敏感的解决方案：（比如把WechatQrcode.php改成WechatQRCode.php, 设置了大小写敏感的设置之后，还是只显示WechatQrcode.php，所以需要第二步操作）**

1. git config --global core.ignorecase false
2. git mv -f WechatQrcode.php WechatQRCode.php