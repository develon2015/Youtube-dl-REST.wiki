## 更新

### 删除配置文件`disk`变量
> 命令`df -h .`即可识别当前磁盘及其用况, 因此可以删除`disk`变量.
```
$ df -h .
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        33G   21G   11G  66% /
```