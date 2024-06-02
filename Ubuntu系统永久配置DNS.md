在Ubuntu系统中，您可以通过编辑/etc/systemd/resolved.conf文件来配置DNS。以下是步骤和示例配置：

打开终端。

输入以下命令以编辑resolved.conf文件：

sudo nano /etc/systemd/resolved.conf

注释掉或删除现有的DNS行，并添加您想要的DNS服务器地址。例如，如果您想要使用Google的DNS服务器，您可以添加：

[Resolve]
DNS=8.8.8.8 8.8.4.4

其中8.8.8.8和8.8.4.4是Google提供的DNS地址。

保存并关闭文件。

重启systemd-resolved服务以应用更改：

sudo systemctl restart systemd-resolved

现在，您的Ubuntu系统将使用您指定的DNS服务器进行名称解析。这些更改是永久性的，即使重启系统后也会保持。