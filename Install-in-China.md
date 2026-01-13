如果你的安装服务器位于中国大陆境内,  访问 github 可能会不成功.
所以安装可能会失败.

1.  推荐从这里下载安装:

https://gitee.com/neilpang/acme.sh

### 安装步骤:

根据 [How-to-install#3-or-git-clone-and-install](https://github.com/acmesh-official/acme.sh/wiki/How-to-install#3-or-git-clone-and-install)

```
git clone https://gitee.com/neilpang/acme.sh.git
cd acme.sh
./acme.sh --install -m my@example.com
```

不要使用！！！gitee版本未更新，可能存在bug（2026.1.13测试，使用dns_tencent出现问题，但是github版本正常）