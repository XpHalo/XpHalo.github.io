TFTP（Trivial File Transfer Protocol）协议运行于 **UDP 69** 端口，对目录权限与根路径映射配置极其严苛。

## 排错与配置避坑要点

1. **服务参数配置**：编辑 `/etc/default/tftpd-hpa`，确保 `TFTP_OPTIONS` 包含 `--secure --create` 参数，允许客户端上传与安全访问。
2. **切勿拼接服务端根路径**：若服务端根目录配置为 `/srv/tftp`，客户端下载文件应执行 `get test.bin`；若误写成 `get /srv/tftp/test.bin` 则会拼接成 `/srv/tftp/srv/tftp/test.bin` 并抛出 `File not found`。
3. **目录权限与防火墙放行**：递归授予目录读写权限并放行 UDP 69 端口：

```bash
chmod -R 777 /srv/tftp
systemctl restart tftpd-hpa
```
