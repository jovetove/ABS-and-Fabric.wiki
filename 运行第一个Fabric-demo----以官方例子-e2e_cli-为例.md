# 运行第一个网络例子 e2e_cli

## 一、Fabric的环境准备

除了在上一篇文章中所叙述的各种软件之外，运行开发运行Fabirc还需要通过Fabirc源码，进行编译和运行docker-compose的网络。一般来说，运行一个网络的基本步骤为：

1. 拉取源代码
2. 编译二进制文件
3. 拉取对应版本的镜像文件
5. 运行docker-compose启动文件
6. 安装链码
7. 应用程序连接

在这个 e2e_cli 例子中，只需前三步就行了，因为在这个例子的启动脚本中运行网络的时候，就把相应的链码安装了上去。

### 1. 拉取源代码

在github上面克隆项目的源代码步骤：

```bash
cd $GOPATH # 切换到go的项目目录

# 在下面创建这样的一个目录
src/github.com/hyperledger/  # mkdir 创建一个空目录

# 然后进入目录
cd $GOPATH/src/github.com/hyperledger/

# 克隆项目　https://github.com/hyperledger/fabric
# 但是我们不在这上面进行克隆，太慢了
# 可以通过码云　拉取github上的仓库，然后使用码云的地址克隆
git clone https://gitee.com/zjianfa/fabric.git

# 完成后目录下面，会多一个fabric 目录，进入fabric目录
cd fabric
```

切换仓库的分支版本：

>  $GOPATH/src/github.com/hyperledger/fabric#

```bash
# 可以先查看分支
git branch
# 切换分支
git checkout release-1.0
```

```bash
# fabric下面的文件信息
root@iZm5e8d4yolzv6gqkg8qtfZ:~/go/src/github.com/hyperledger/fabric# ll
total 524
drwxr-xr-x 28 root root   4096 Apr 11 12:41 ./
drwxr-xr-x  4 root root   4096 Apr 11 12:56 ../
drwxr-xr-x  8 root root   4096 Apr 10 17:57 bccsp/
drwxr-xr-x 11 root root   4096 Apr 10 17:57 bddtests/
drwxr-xr-x  4 root root   4096 Apr 11 13:52 build/
-rw-r--r--  1 root root 332781 Apr 10 17:57 CHANGELOG.md
-rw-r--r--  1 root root     13 Apr 10 17:57 ci.properties
-rw-r--r--  1 root root    597 Apr 10 17:46 CODE_OF_CONDUCT.md
drwxr-xr-x 17 root root   4096 Apr 10 17:57 common/
-rw-r--r--  1 root root    664 Apr 10 17:57 CONTRIBUTING.md
drwxr-xr-x 17 root root   4096 Apr 10 17:57 core/
drwxr-xr-x  4 root root   4096 Apr 10 17:57 devenv/
-rw-r--r--  1 root root   3251 Apr 10 17:57 docker-env.mk
-rw-r--r--  1 root root    101 Apr 10 17:57 .dockerignore
drwxr-xr-x  4 root root   4096 Apr 10 17:57 docs/
drwxr-xr-x  4 root root   4096 Apr 10 17:57 events/
drwxr-xr-x  8 root root   4096 Apr 10 17:57 examples/
drwxr-xr-x  8 root root   4096 Apr 11 15:23 .git/
-rwxr-xr-x  1 root root    199 Apr 10 17:57 .gitattributes*
drwxr-xr-x  2 root root   4096 Apr 10 17:57 .github/
-rwxr-xr-x  1 root root    828 Apr 10 17:57 .gitignore*
-rw-r--r--  1 root root     62 Apr 10 17:57 .gitreview
drwxr-xr-x 14 root root   4096 Apr 10 17:57 gossip/
drwxr-xr-x  2 root root   4096 Apr 10 17:57 gotools/
drwxr-xr-x 12 root root   4096 Apr 10 17:57 images/
-rw-r--r--  1 root root  11358 Apr 10 17:46 LICENSE
-rwxr-xr-x  1 root root  17111 Apr 10 17:57 Makefile*
-rw-r--r--  1 root root   3201 Apr 10 17:57 mkdocs.yml
drwxr-xr-x  4 root root   4096 Apr 10 17:57 msp/
drwxr-xr-x 12 root root   4096 Apr 10 17:57 orderer/
drwxr-xr-x  9 root root   4096 Apr 10 17:57 peer/
drwxr-xr-x  3 root root   4096 Apr 10 17:57 proposals/
drwxr-xr-x 10 root root   4096 Apr 10 17:57 protos/
-rw-r--r--  1 root root   3987 Apr 10 17:57 README.md
drwxr-xr-x  4 root root   4096 Apr 11 16:04 release/
drwxr-xr-x  2 root root   4096 Apr 10 17:57 release_notes/
drwxr-xr-x  3 root root   4096 Apr 10 17:57 sampleconfig/
drwxr-xr-x  2 root root   4096 Apr 10 17:57 scripts/
-rw-r--r--  1 root root    316 Apr 10 17:57 settings.gradle
drwxr-xr-x  7 root root   4096 Apr 10 17:57 test/
-rw-r--r--  1 root root    301 Apr 10 17:57 tox.ini
-rw-r--r--  1 root root   2428 Apr 10 17:57 .travis.yml
drwxr-xr-x  2 root root   4096 Apr 10 17:57 unit-test/
drwxr-xr-x  7 root root   4096 Apr 10 17:57 vendor/
```

### 2. 编译二进制文件，并将它们放到系统中去

fabric的启动需要用到的配置文件，是采用 `cryptogen`、`configtxgen` 二进制工具产生的

cryptogen: 用于产生orderer、peer节点所需要的证书.

configtxgen: 用于产生交易配置文件，在Orderer创建传世块、Peer加入channel时候需要用到的配置文件.

>  $GOPATH/src/github.com/hyperledger/fabric#

```bash
# 可能会报错，注意按照报错信息，按照相应的依赖
sudo apt install libtool libltdl-dev # 先安装一下库
make cryptogen
make configtxgen

# 成功后，将会在相应的目录生成文件
cd build/bin
# 查看文件
ll 
```

```bash
# 结果信息
total 24592
drwxr-xr-x 2 root root     4096 Apr 11 16:02 ./
drwxr-xr-x 4 root root     4096 Apr 11 13:52 ../
-rwxr-xr-x 1 root root 16200828 Apr 11 13:52 configtxgen*
-rwxr-xr-x 1 root root  8969704 Apr 11 16:02 cryptogen*
```

移动它们到系统目录，这样全局都可以使用

```bash
[root@VM_0_13_centos bin]# cp cryptogen  configtxgen /usr/local/bin
[root@VM_0_13_centos bin]# cd /usr/local/bin
[root@VM_0_13_centos bin]# ls
configtxgen  cryptogen  docker-compose
[root@VM_0_13_centos bin]# ll
total 41440
-rwxr-xr-x 1 root root 16502419 Mar 11 10:02 configtxgen
-rwxr-xr-x 1 root root  8895392 Mar 11 10:02 cryptogen
-rwxr-xr-x 1 root root 17031320 Mar 11 00:04 docker-compose
[root@VM_0_13_centos bin]# which cryptogen
/usr/local/bin/cryptogen
```


### 3. 运行第一个例子 -- e2e_cli

>  $GOPATH/src/github.com/hyperledger/fabric#

```bash
# 进入项目目录
cd /examples/e2e_cli
ll
```
```bash
# 结果  列出该文件夹下的所有文件信息
total 112
drwxr-xr-x 7 root root  4096 Apr 19 20:46 ./
drwxr-xr-x 8 root root  4096 Apr 10 17:57 ../
drwxr-xr-x 2 root root  4096 Apr 19 20:46 base/
drwxr-xr-x 2 root root  4096 Apr 19 20:46 channel-artifacts/
-rw-r--r-- 1 root root  5013 Apr 10 17:57 configtx.yaml
drwxr-xr-x 4 root root  4096 Apr 19 20:46 crypto-config/
-rw-r--r-- 1 root root  3858 Apr 10 17:57 crypto-config.yaml
-rw-r--r-- 1 root root  2677 Apr 10 17:57 docker-compose-cli.yaml
-rw-r--r-- 1 root root  2005 Apr 10 17:57 docker-compose-couch.yaml
-rw-r--r-- 1 root root  2517 Apr 10 17:57 docker-compose-e2e-template.yaml
-rw-r--r-- 1 root root  2725 Apr 19 20:46 docker-compose-e2e.yaml
-rwxr-xr-x 1 root root  2119 Apr 10 17:57 download-dockerimages.sh*
-rw-r--r-- 1 root root 41711 Apr 10 17:57 end-to-end.rst
drwxr-xr-x 3 root root  4096 Apr 10 17:57 examples/
-rwxr-xr-x 1 root root  3588 Apr 10 17:57 generateArtifacts.sh*
-rwxr-xr-x 1 root root  2617 Apr 10 17:57 network_setup.sh*
drwxr-xr-x 2 root root  4096 Apr 10 17:57 scripts/
```

**下载对应版本的docker镜像**


```bash
bash download-dockerimages.sh -c x86_64-1.0.0 -f x86_64-1.0.0
# 运行查看docker 镜像
docker images
```
```bash
REPOSITORY                            TAG                 IMAGE ID            CREATED             SIZE
hyperledger/fabric-baseimage          x86_64-0.3.2        c92d9fdee998        2 years ago         1.26GB
hyperledger/fabric-tools              latest              0403fd1c72c7        2 years ago         1.32GB
hyperledger/fabric-tools              x86_64-1.0.0        0403fd1c72c7        2 years ago         1.32GB
hyperledger/fabric-couchdb            latest              2fbdbf3ab945        2 years ago         1.48GB
hyperledger/fabric-couchdb            x86_64-1.0.0        2fbdbf3ab945        2 years ago         1.48GB
hyperledger/fabric-kafka              latest              dbd3f94de4b5        2 years ago         1.3GB
hyperledger/fabric-kafka              x86_64-1.0.0        dbd3f94de4b5        2 years ago         1.3GB
hyperledger/fabric-zookeeper          latest              e545dbf1c6af        2 years ago         1.31GB
hyperledger/fabric-zookeeper          x86_64-1.0.0        e545dbf1c6af        2 years ago         1.31GB
hyperledger/fabric-orderer            latest              e317ca5638ba        2 years ago         179MB
hyperledger/fabric-orderer            x86_64-1.0.0        e317ca5638ba        2 years ago         179MB
hyperledger/fabric-peer               latest              6830dcd7b9b5        2 years ago         182MB
hyperledger/fabric-peer               x86_64-1.0.0        6830dcd7b9b5        2 years ago         182MB
hyperledger/fabric-javaenv            latest              8948126f0935        2 years ago         1.42GB
hyperledger/fabric-javaenv            x86_64-1.0.0        8948126f0935        2 years ago         1.42GB
hyperledger/fabric-ccenv              latest              7182c260a5ca        2 years ago         1.29GB
hyperledger/fabric-ccenv              x86_64-1.0.0        7182c260a5ca        2 years ago         1.29GB
hyperledger/fabric-ca                 latest              a15c59ecda5b        2 years ago         238MB
hyperledger/fabric-ca                 x86_64-1.0.0        a15c59ecda5b        2 years ago         238MB
hyperledger/fabric-baseos             x86_64-0.3.1        4b0cab202084        2 years ago         157MB
```

```
./network_setup.sh up # 启动项目
```

1. 编译生成Fabric公私钥、证书的程序，程序在目录：fabric/release/linux-amd64/bin

2. 基于configtx.yaml生成创世区块和通道相关信息，并保存在channel-artifacts文件夹。

3. 基于crypto-config.yaml生成公私钥和证书信息，并保存在crypto-config文件夹中。

4. 基于docker-compose-cli.yaml启动1Orderer+4Peer+1CLI的Fabric容器。

5. 在CLI启动的时候，会运行scripts/script.sh文件，这个脚本文件包含了创建Channel，加入Channel，安装Example02，运行Example02等功能。

成功后界面如下：
![](https://cdn.jsdelivr.net/gh/zjianfa/Picture/20200419214641.png)

详细的输出信息见附录. 如果最后没有出现上图的样子，其中的错误信息可以在这个[链接](https://www.jianshu.com/p/bb9846db6998)中寻找。


### 测试网络

在官方例子中，channel名字是mychannel，链码的名字是mycc。首先进入cli：
```bash
docker exec -it cli bash
```

在cli容器里查询初始值：
```bash
peer chaincode query -C mychannel -n mycc -c '{"Args":["query","a"]}'  
peer chaincode query -C mychannel -n mycc -c '{"Args":["query","b"]}' 

# 退出容器
```
重新回到e2e_cli目录下，关闭网络:
```bash
./network_setup.sh down
```




## 参考文献

1. [fabric部署e2e_cli单节点和first-network示例及相关错误](https://blog.csdn.net/u012149181/article/details/80338173)
2. [Hyperledger Fabric部署的坑(更新中)](https://www.jianshu.com/p/bb9846db6998)

## 附录
下面是运行中所有的输出信息(有点长，所以这篇文章到此结束)：
```bash
setting to default channel 'mychannel'
WARNING: The CHANNEL_NAME variable is not set. Defaulting to a blank string.
WARNING: The TIMEOUT variable is not set. Defaulting to a blank string.
Stopping cli                    ... done
Stopping peer1.org2.example.com ... done
Stopping peer0.org1.example.com ... done
Stopping orderer.example.com    ... done
Stopping peer0.org2.example.com ... done
Stopping peer1.org1.example.com ... done
Removing cli                    ... done
Removing peer1.org2.example.com ... done
Removing peer0.org1.example.com ... done
Removing orderer.example.com    ... done
Removing peer0.org2.example.com ... done
Removing peer1.org1.example.com ... done
Removing network e2e_cli_default
8a27565a3188
356e1b8a054f
bc4695ff36e3
Untagged: dev-peer1.org2.example.com-mycc-1.0:latest
Deleted: sha256:2aeea2a87819d2a7ea9187af2ef69e0afc504a39f7e715bb672c19475139c722
Deleted: sha256:4b183639a23fa26af00243c0e77ac9b430f5d0206691d6d6ffcf6a7c13d90873
Deleted: sha256:3fde0c87c2dbea35454cb02f077e9bacf9ce1f7314f06cb041e32c56409c998a
Deleted: sha256:4941b298a8486d1c46baf7d90751bfeec5714d93fe23c5e205038526c22b1ade
Deleted: sha256:7972dc25366e94b62e6d68951402cd6413b6ca6e6758ed091487875eeb3f3a1a
Deleted: sha256:f96527946f220488b5de84f97d7aeb3b738a0f077b65a4678f05d67f7d520277
Deleted: sha256:f0099f215259b7148da8567f76c3322e2e95ee47e057198322a44762a4724881
Untagged: dev-peer0.org1.example.com-mycc-1.0:latest
Deleted: sha256:86c536c58a1779f6f7ebc40793897a366a58d18ca56fd95e0d42e6b4f9d0b42a
Deleted: sha256:34a6aa20304a29ba8da7635ea2d66c028f3d90383bcc5517833aa392b0731fd7
Deleted: sha256:b567059381eb9948f82578e793a3ae16d694cd64c2b9436aaa47d7b17ebf0f82
Deleted: sha256:2e914b0539de783a8e9d5ee2d4715ed653ae3194a94f34ebe78a101c4a1c0c15
Deleted: sha256:a379ae778b11e5b65f130cc02b48176a3c3a8d844a7f0181f4ea914d2d75f197
Deleted: sha256:6a58604f9292d638654726a0e30a33838f0606c9c954ca0eaed324d51a5bf786
Deleted: sha256:291678720e5ceae78b56bfbe912693813cb586ca775b58dbf72d79541ee25e76
Untagged: dev-peer0.org2.example.com-mycc-1.0:latest
Deleted: sha256:716afd7dfc822c9dd47c80b0b92c9465833c03644b3d0ece187d3899bc16aa0a
Deleted: sha256:1dba94416cb6b5a5a0cce9205a277a77aa6b63b3cd43a4cf628590ec07b28a14
Deleted: sha256:1f3130a248ef08531299d45b33f1e79d4ccbd201739ff55e719cb0e0450aec81
Deleted: sha256:e606b35c5a19667cbf4278509d8ffc2c426d8b9ce5608819ba93a4d4b3d116c6
Deleted: sha256:cafd1410f56e9e82810a168e4b815031072750cec8f23029827688864e91dcd6
Deleted: sha256:10f744f1bc360fc3846d4bcb62a304317e32a6ec5a6f2b4035545cad37a43ba7
Deleted: sha256:94f5f1ee27886df3878ed56da8dac7a7fd74b4cf1f7b852dcd36c878634c4df6
root@iZm5e8d4yolzv6gqkg8qtfZ:~/go/src/github.com/hyperledger/fabric/examples/e2e_cli# ./network_setup.sh ip
setting to default channel 'mychannel'
Usage: ./network_setup <up|down> <$channel-name> <$cli_timeout> <couchdb>.\nThe arguments must be in order.
root@iZm5e8d4yolzv6gqkg8qtfZ:~/go/src/github.com/hyperledger/fabric/examples/e2e_cli# ./network_setup.sh up
setting to default channel 'mychannel'
mychannel

Using cryptogen -> /root/go/src/github.com/hyperledger/fabric/examples/e2e_cli/../../release/linux-amd64/bin/cryptogen

##########################################################
##### Generate certificates using cryptogen tool #########
##########################################################
org1.example.com
org2.example.com

Using configtxgen -> /root/go/src/github.com/hyperledger/fabric/examples/e2e_cli/../../release/linux-amd64/bin/configtxgen
##########################################################
#########  Generating Orderer Genesis block ##############
##########################################################
2020-04-19 21:44:23.417 CST [common/configtx/tool] main -> INFO 001 Loading configuration
2020-04-19 21:44:23.432 CST [common/configtx/tool] doOutputBlock -> INFO 002 Generating genesis block
2020-04-19 21:44:23.434 CST [common/configtx/tool] doOutputBlock -> INFO 003 Writing genesis block

#################################################################
### Generating channel configuration transaction 'channel.tx' ###
#################################################################
2020-04-19 21:44:23.441 CST [common/configtx/tool] main -> INFO 001 Loading configuration
2020-04-19 21:44:23.444 CST [common/configtx/tool] doOutputChannelCreateTx -> INFO 002 Generating new channel configtx
2020-04-19 21:44:23.445 CST [common/configtx/tool] doOutputChannelCreateTx -> INFO 003 Writing new channel tx

#################################################################
#######    Generating anchor peer update for Org1MSP   ##########
#################################################################
2020-04-19 21:44:23.452 CST [common/configtx/tool] main -> INFO 001 Loading configuration
2020-04-19 21:44:23.455 CST [common/configtx/tool] doOutputAnchorPeersUpdate -> INFO 002 Generating anchor peer update
2020-04-19 21:44:23.456 CST [common/configtx/tool] doOutputAnchorPeersUpdate -> INFO 003 Writing anchor peer update

#################################################################
#######    Generating anchor peer update for Org2MSP   ##########
#################################################################
2020-04-19 21:44:23.463 CST [common/configtx/tool] main -> INFO 001 Loading configuration
2020-04-19 21:44:23.466 CST [common/configtx/tool] doOutputAnchorPeersUpdate -> INFO 002 Generating anchor peer update
2020-04-19 21:44:23.466 CST [common/configtx/tool] doOutputAnchorPeersUpdate -> INFO 003 Writing anchor peer update

Creating network "e2e_cli_default" with the default driver
Creating peer1.org1.example.com ... done
Creating orderer.example.com    ... done
Creating peer1.org2.example.com ... done
Creating peer0.org1.example.com ... done
Creating peer0.org2.example.com ... done
Creating cli                    ... done

 ____    _____      _      ____    _____           _____   ____    _____ 
/ ___|  |_   _|    / \    |  _ \  |_   _|         | ____| |___ \  | ____|
\___ \    | |     / _ \   | |_) |   | |    _____  |  _|     __) | |  _|  
 ___) |   | |    / ___ \  |  _ <    | |   |_____| | |___   / __/  | |___ 
|____/    |_|   /_/   \_\ |_| \_\   |_|           |_____| |_____| |_____|

Channel name : mychannel
Creating channel...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
2020-04-19 13:44:29.887 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:29.887 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:29.899 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:29.899 UTC [msp] GetLocalMSP -> DEBU 004 Returning existing local MSP
2020-04-19 13:44:29.899 UTC [msp] GetDefaultSigningIdentity -> DEBU 005 Obtaining default signing identity
2020-04-19 13:44:29.900 UTC [msp] GetLocalMSP -> DEBU 006 Returning existing local MSP
2020-04-19 13:44:29.900 UTC [msp] GetDefaultSigningIdentity -> DEBU 007 Obtaining default signing identity
2020-04-19 13:44:29.900 UTC [msp/identity] Sign -> DEBU 008 Sign: plaintext: 0A8C060A074F7267314D53501280062D...53616D706C65436F6E736F727469756D 
2020-04-19 13:44:29.900 UTC [msp/identity] Sign -> DEBU 009 Sign: digest: 99C87AF52EC77863190B1D968ACD5F2ED796204AF89E05B39152BE6F9C2F1782 
2020-04-19 13:44:29.900 UTC [msp] GetLocalMSP -> DEBU 00a Returning existing local MSP
2020-04-19 13:44:29.900 UTC [msp] GetDefaultSigningIdentity -> DEBU 00b Obtaining default signing identity
2020-04-19 13:44:29.900 UTC [msp] GetLocalMSP -> DEBU 00c Returning existing local MSP
2020-04-19 13:44:29.900 UTC [msp] GetDefaultSigningIdentity -> DEBU 00d Obtaining default signing identity
2020-04-19 13:44:29.900 UTC [msp/identity] Sign -> DEBU 00e Sign: plaintext: 0AC3060A1508021A0608BDABF1F40522...E3BF475E0479958F6A3A2828E120F4F7 
2020-04-19 13:44:29.900 UTC [msp/identity] Sign -> DEBU 00f Sign: digest: 80FDC1C440C07006BCC08941EE334A922F2C0566429E759E78E4471A10055E0E 
2020-04-19 13:44:30.089 UTC [msp] GetLocalMSP -> DEBU 010 Returning existing local MSP
2020-04-19 13:44:30.089 UTC [msp] GetDefaultSigningIdentity -> DEBU 011 Obtaining default signing identity
2020-04-19 13:44:30.089 UTC [msp] GetLocalMSP -> DEBU 012 Returning existing local MSP
2020-04-19 13:44:30.089 UTC [msp] GetDefaultSigningIdentity -> DEBU 013 Obtaining default signing identity
2020-04-19 13:44:30.089 UTC [msp/identity] Sign -> DEBU 014 Sign: plaintext: 0AC3060A1508021A0608BEABF1F40522...ABE6E32D990412080A021A0012021A00 
2020-04-19 13:44:30.089 UTC [msp/identity] Sign -> DEBU 015 Sign: digest: 7B26B026A9D33F77A7C4D5C6AE8164F69594AA9813AAFEA504AFCDF1E2652E65 
2020-04-19 13:44:30.116 UTC [channelCmd] readBlock -> DEBU 016 Got status:*orderer.DeliverResponse_Status 
2020-04-19 13:44:30.116 UTC [msp] GetLocalMSP -> DEBU 017 Returning existing local MSP
2020-04-19 13:44:30.116 UTC [msp] GetDefaultSigningIdentity -> DEBU 018 Obtaining default signing identity
2020-04-19 13:44:30.137 UTC [channelCmd] InitCmdFactory -> INFO 019 Endorser and orderer connections initialized
2020-04-19 13:44:30.340 UTC [msp] GetLocalMSP -> DEBU 01a Returning existing local MSP
2020-04-19 13:44:30.340 UTC [msp] GetDefaultSigningIdentity -> DEBU 01b Obtaining default signing identity
2020-04-19 13:44:30.340 UTC [msp] GetLocalMSP -> DEBU 01c Returning existing local MSP
2020-04-19 13:44:30.340 UTC [msp] GetDefaultSigningIdentity -> DEBU 01d Obtaining default signing identity
2020-04-19 13:44:30.340 UTC [msp/identity] Sign -> DEBU 01e Sign: plaintext: 0AC3060A1508021A0608BEABF1F40522...91D3FD930E4E12080A021A0012021A00 
2020-04-19 13:44:30.340 UTC [msp/identity] Sign -> DEBU 01f Sign: digest: 5FDFE5DBD6A815D253E9A79D59121C343C1906D1E9AC27C4B8C3696686ECF045 
2020-04-19 13:44:30.345 UTC [channelCmd] readBlock -> DEBU 020 Received block:0 
2020-04-19 13:44:30.347 UTC [main] main -> INFO 021 Exiting.....
===================== Channel "mychannel" is created successfully ===================== 

Having all peers join the channel...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
2020-04-19 13:44:30.416 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:30.417 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:30.419 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:30.420 UTC [msp/identity] Sign -> DEBU 004 Sign: plaintext: 0A8A070A5C08011A0C08BEABF1F40510...27A18FF09BF01A080A000A000A000A00 
2020-04-19 13:44:30.420 UTC [msp/identity] Sign -> DEBU 005 Sign: digest: 849BE11AA522A7888D61D181F15F07A94C84275B569A41314486A44E8676D7E1 
2020-04-19 13:44:30.469 UTC [channelCmd] executeJoin -> INFO 006 Peer joined the channel!
2020-04-19 13:44:30.469 UTC [main] main -> INFO 007 Exiting.....
===================== PEER0 joined on the channel "mychannel" ===================== 

CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer1.org1.example.com:7051
2020-04-19 13:44:32.513 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:32.513 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:32.516 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:32.516 UTC [msp/identity] Sign -> DEBU 004 Sign: plaintext: 0A8A070A5C08011A0C08C0ABF1F40510...27A18FF09BF01A080A000A000A000A00 
2020-04-19 13:44:32.516 UTC [msp/identity] Sign -> DEBU 005 Sign: digest: AC4FD3528A2783204DD7D4403B769C8806EE95BD0B1AD5EBDBF2209B6D811F92 
2020-04-19 13:44:32.607 UTC [channelCmd] executeJoin -> INFO 006 Peer joined the channel!
2020-04-19 13:44:32.607 UTC [main] main -> INFO 007 Exiting.....
===================== PEER1 joined on the channel "mychannel" ===================== 

CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org2.example.com:7051
2020-04-19 13:44:34.658 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:34.658 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:34.664 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:34.664 UTC [msp/identity] Sign -> DEBU 004 Sign: plaintext: 0A8A070A5C08011A0C08C2ABF1F40510...27A18FF09BF01A080A000A000A000A00 
2020-04-19 13:44:34.664 UTC [msp/identity] Sign -> DEBU 005 Sign: digest: CAC433CFB9BEE256866305E6DD5204F142C7B768F9C414B1C54A4D7B351F8967 
2020-04-19 13:44:34.715 UTC [channelCmd] executeJoin -> INFO 006 Peer joined the channel!
2020-04-19 13:44:34.716 UTC [main] main -> INFO 007 Exiting.....
===================== PEER2 joined on the channel "mychannel" ===================== 

CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer1.org2.example.com:7051
2020-04-19 13:44:36.766 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:36.766 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:36.769 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:36.769 UTC [msp/identity] Sign -> DEBU 004 Sign: plaintext: 0A8A070A5C08011A0C08C4ABF1F40510...27A18FF09BF01A080A000A000A000A00 
2020-04-19 13:44:36.769 UTC [msp/identity] Sign -> DEBU 005 Sign: digest: F85BA47EF36F9AFC96266C7C33C97C26DA3AF025754BA853352A08A61462A0A2 
2020-04-19 13:44:36.816 UTC [channelCmd] executeJoin -> INFO 006 Peer joined the channel!
2020-04-19 13:44:36.816 UTC [main] main -> INFO 007 Exiting.....
===================== PEER3 joined on the channel "mychannel" ===================== 

Updating anchor peers for org1...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
2020-04-19 13:44:38.865 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:38.865 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:38.868 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:38.869 UTC [msp] GetLocalMSP -> DEBU 004 Returning existing local MSP
2020-04-19 13:44:38.869 UTC [msp] GetDefaultSigningIdentity -> DEBU 005 Obtaining default signing identity
2020-04-19 13:44:38.869 UTC [msp] GetLocalMSP -> DEBU 006 Returning existing local MSP
2020-04-19 13:44:38.869 UTC [msp] GetDefaultSigningIdentity -> DEBU 007 Obtaining default signing identity
2020-04-19 13:44:38.869 UTC [msp/identity] Sign -> DEBU 008 Sign: plaintext: 0A8C060A074F7267314D53501280062D...2A0641646D696E732A0641646D696E73 
2020-04-19 13:44:38.869 UTC [msp/identity] Sign -> DEBU 009 Sign: digest: 1CBDAB5A09E0607D7BF168E5C2C0FCFAF56280F7D2968DAAEE19E63073A99D16 
2020-04-19 13:44:38.869 UTC [msp] GetLocalMSP -> DEBU 00a Returning existing local MSP
2020-04-19 13:44:38.869 UTC [msp] GetDefaultSigningIdentity -> DEBU 00b Obtaining default signing identity
2020-04-19 13:44:38.869 UTC [msp] GetLocalMSP -> DEBU 00c Returning existing local MSP
2020-04-19 13:44:38.869 UTC [msp] GetDefaultSigningIdentity -> DEBU 00d Obtaining default signing identity
2020-04-19 13:44:38.869 UTC [msp/identity] Sign -> DEBU 00e Sign: plaintext: 0AC3060A1508021A0608C6ABF1F40522...638107E0AA7484E6E4ECAC573D65FD97 
2020-04-19 13:44:38.869 UTC [msp/identity] Sign -> DEBU 00f Sign: digest: 4638A291913D78E7A92B09067E102681840C39EB2CB985FAC99EE4CFA30D929D 
2020-04-19 13:44:38.903 UTC [main] main -> INFO 010 Exiting.....
===================== Anchor peers for org "Org1MSP" on "mychannel" is updated successfully ===================== 

Updating anchor peers for org2...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org2.example.com:7051
2020-04-19 13:44:43.954 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:43.954 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:43.959 UTC [channelCmd] InitCmdFactory -> INFO 003 Endorser and orderer connections initialized
2020-04-19 13:44:43.959 UTC [msp] GetLocalMSP -> DEBU 004 Returning existing local MSP
2020-04-19 13:44:43.959 UTC [msp] GetDefaultSigningIdentity -> DEBU 005 Obtaining default signing identity
2020-04-19 13:44:43.959 UTC [msp] GetLocalMSP -> DEBU 006 Returning existing local MSP
2020-04-19 13:44:43.959 UTC [msp] GetDefaultSigningIdentity -> DEBU 007 Obtaining default signing identity
2020-04-19 13:44:43.960 UTC [msp/identity] Sign -> DEBU 008 Sign: plaintext: 0A8C060A074F7267324D53501280062D...2A0641646D696E732A0641646D696E73 
2020-04-19 13:44:43.960 UTC [msp/identity] Sign -> DEBU 009 Sign: digest: E2686700C5D4E289E8A5992038AF378343102DEF3E92E0AE0F52C31B196F71DF 
2020-04-19 13:44:43.960 UTC [msp] GetLocalMSP -> DEBU 00a Returning existing local MSP
2020-04-19 13:44:43.960 UTC [msp] GetDefaultSigningIdentity -> DEBU 00b Obtaining default signing identity
2020-04-19 13:44:43.960 UTC [msp] GetLocalMSP -> DEBU 00c Returning existing local MSP
2020-04-19 13:44:43.960 UTC [msp] GetDefaultSigningIdentity -> DEBU 00d Obtaining default signing identity
2020-04-19 13:44:43.960 UTC [msp/identity] Sign -> DEBU 00e Sign: plaintext: 0AC3060A1508021A0608CBABF1F40522...ED8E5F42EF5A190D3120A4857B296163 
2020-04-19 13:44:43.960 UTC [msp/identity] Sign -> DEBU 00f Sign: digest: 00DAE9A9D2078AD4A846777214BD6941C7D31D5699A08076AC4B85DACB532672 
2020-04-19 13:44:43.995 UTC [main] main -> INFO 010 Exiting.....
===================== Anchor peers for org "Org2MSP" on "mychannel" is updated successfully ===================== 

Installing chaincode on org1/peer0...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
2020-04-19 13:44:49.047 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:49.047 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:49.047 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:44:49.047 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:44:49.110 UTC [golang-platform] getCodeFromFS -> DEBU 005 getCodeFromFS github.com/hyperledger/fabric/examples/chaincode/go/chaincode_example02
2020-04-19 13:44:49.374 UTC [golang-platform] func1 -> DEBU 006 Discarding GOROOT package fmt
2020-04-19 13:44:49.374 UTC [golang-platform] func1 -> DEBU 007 Discarding provided package github.com/hyperledger/fabric/core/chaincode/shim
2020-04-19 13:44:49.374 UTC [golang-platform] func1 -> DEBU 008 Discarding provided package github.com/hyperledger/fabric/protos/peer
2020-04-19 13:44:49.374 UTC [golang-platform] func1 -> DEBU 009 Discarding GOROOT package strconv
2020-04-19 13:44:49.375 UTC [golang-platform] GetDeploymentPayload -> DEBU 00a done
2020-04-19 13:44:49.376 UTC [msp/identity] Sign -> DEBU 00b Sign: plaintext: 0A8A070A5C08031A0C08D1ABF1F40510...5F74FD270000FFFFCEF44F9B002C0000 
2020-04-19 13:44:49.376 UTC [msp/identity] Sign -> DEBU 00c Sign: digest: 7B36C377BFCE53A374C50E247CD001316369C35735CC6277A65AB8D009A76736 
2020-04-19 13:44:49.385 UTC [chaincodeCmd] install -> DEBU 00d Installed remotely response:<status:200 payload:"OK" > 
2020-04-19 13:44:49.385 UTC [main] main -> INFO 00e Exiting.....
===================== Chaincode is installed on remote peer PEER0 ===================== 

Install chaincode on org2/peer2...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org2.example.com:7051
2020-04-19 13:44:49.435 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:49.435 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:49.435 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:44:49.435 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:44:49.504 UTC [golang-platform] getCodeFromFS -> DEBU 005 getCodeFromFS github.com/hyperledger/fabric/examples/chaincode/go/chaincode_example02
2020-04-19 13:44:49.673 UTC [golang-platform] func1 -> DEBU 006 Discarding GOROOT package fmt
2020-04-19 13:44:49.673 UTC [golang-platform] func1 -> DEBU 007 Discarding provided package github.com/hyperledger/fabric/core/chaincode/shim
2020-04-19 13:44:49.673 UTC [golang-platform] func1 -> DEBU 008 Discarding provided package github.com/hyperledger/fabric/protos/peer
2020-04-19 13:44:49.673 UTC [golang-platform] func1 -> DEBU 009 Discarding GOROOT package strconv
2020-04-19 13:44:49.673 UTC [golang-platform] GetDeploymentPayload -> DEBU 00a done
2020-04-19 13:44:49.674 UTC [msp/identity] Sign -> DEBU 00b Sign: plaintext: 0A8A070A5C08031A0C08D1ABF1F40510...5F74FD270000FFFFCEF44F9B002C0000 
2020-04-19 13:44:49.675 UTC [msp/identity] Sign -> DEBU 00c Sign: digest: B0FA87F0221B98A68F355074483053D06FE72063C23D6F2657871D758F18F2DD 
2020-04-19 13:44:49.680 UTC [chaincodeCmd] install -> DEBU 00d Installed remotely response:<status:200 payload:"OK" > 
2020-04-19 13:44:49.680 UTC [main] main -> INFO 00e Exiting.....
===================== Chaincode is installed on remote peer PEER2 ===================== 

Instantiating chaincode on org2/peer2...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org2.example.com:7051
2020-04-19 13:44:49.726 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:44:49.726 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:44:49.729 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:44:49.729 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:44:49.729 UTC [msp/identity] Sign -> DEBU 005 Sign: plaintext: 0A95070A6708031A0C08D1ABF1F40510...324D53500A04657363630A0476736363 
2020-04-19 13:44:49.729 UTC [msp/identity] Sign -> DEBU 006 Sign: digest: 4D896BFCC5D6DE84B2B2CA4CD1BC16F76E090E5B35490BC072B575532A2B9920 
2020-04-19 13:45:18.646 UTC [msp/identity] Sign -> DEBU 007 Sign: plaintext: 0A95070A6708031A0C08D1ABF1F40510...1F6E504030DF5D95EDD2C1A879528D10 
2020-04-19 13:45:18.646 UTC [msp/identity] Sign -> DEBU 008 Sign: digest: 5AB1CC4864A7D526B0493FFA9940DD3200B025D7912B045F8903698EE9A803B9 
2020-04-19 13:45:18.651 UTC [main] main -> INFO 009 Exiting.....
===================== Chaincode Instantiation on PEER2 on channel 'mychannel' is successful ===================== 

Querying chaincode on org1/peer0...
===================== Querying on PEER0 on channel 'mychannel'... ===================== 
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
Attempting to Query PEER0 ...3 secs

2020-04-19 13:45:21.718 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:45:21.718 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:45:21.719 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:45:21.719 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:45:21.719 UTC [msp/identity] Sign -> DEBU 005 Sign: plaintext: 0A95070A6708031A0C08F1ABF1F40510...6D7963631A0A0A0571756572790A0161 
2020-04-19 13:45:21.719 UTC [msp/identity] Sign -> DEBU 006 Sign: digest: 2D2FDBD427E0AB3C1C22ADFAE3FBED77C28E71400FE32EEE3BC002ED2D1D14CA 
Query Result: 100
2020-04-19 13:45:49.951 UTC [main] main -> INFO 007 Exiting.....
===================== Query on PEER0 on channel 'mychannel' is successful ===================== 
Sending invoke transaction on org1/peer0...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org1MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
2020-04-19 13:45:50.005 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:45:50.006 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:45:50.008 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:45:50.008 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:45:50.009 UTC [msp/identity] Sign -> DEBU 005 Sign: plaintext: 0A94070A6608031A0B088EACF1F40510...696E766F6B650A01610A01620A023130 
2020-04-19 13:45:50.009 UTC [msp/identity] Sign -> DEBU 006 Sign: digest: D1CA028BE51DC4F3ED7E951631A5FB12D3FF23E28E8E4F55D7F37311401E359A 
2020-04-19 13:45:50.030 UTC [msp/identity] Sign -> DEBU 007 Sign: plaintext: 0A94070A6608031A0B088EACF1F40510...82679BE4EAF4E8F71F5AD81254F8A720 
2020-04-19 13:45:50.030 UTC [msp/identity] Sign -> DEBU 008 Sign: digest: 3553E963665D14C0F52FFBF0549EAEF0A1CB0C10D58644B391094D243C544567 
2020-04-19 13:45:50.034 UTC [chaincodeCmd] chaincodeInvokeOrQuery -> DEBU 009 ESCC invoke result: version:1 response:<status:200 message:"OK" > payload:"\n A\r\302v\033\235\356\035\306k\323\241\204\244^\226\203\307\035\264\275\277\2355qd]\347\026\262\035\033\022Y\nE\022\024\n\004lscc\022\014\n\n\n\004mycc\022\002\010\003\022-\n\004mycc\022%\n\007\n\001a\022\002\010\003\n\007\n\001b\022\002\010\003\032\007\n\001a\032\00290\032\010\n\001b\032\003210\032\003\010\310\001\"\013\022\004mycc\032\0031.0" endorsement:<endorser:"\n\007Org1MSP\022\374\005-----BEGIN -----\nMIICGDCCAb+gAwIBAgIQen3jwWd3vpDiHz83LV2QVTAKBggqhkjOPQQDAjBzMQsw\nCQYDVQQGEwJVUzETMBEGA1UECBMKQ2FsaWZvcm5pYTEWMBQGA1UEBxMNU2FuIEZy\nYW5jaXNjbzEZMBcGA1UEChMQb3JnMS5leGFtcGxlLmNvbTEcMBoGA1UEAxMTY2Eu\nb3JnMS5leGFtcGxlLmNvbTAeFw0yMDA0MTkxMzM5MjNaFw0zMDA0MTcxMzM5MjNa\nMFsxCzAJBgNVBAYTAlVTMRMwEQYDVQQIEwpDYWxpZm9ybmlhMRYwFAYDVQQHEw1T\nYW4gRnJhbmNpc2NvMR8wHQYDVQQDExZwZWVyMC5vcmcxLmV4YW1wbGUuY29tMFkw\nEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEkJIRmQjJkpAjKYIyFcWRcCoyMmw96EQP\nZgZRWCDRpzW1LqZK+FtQiMdaouaIuKZKe/KOS9DO1sG34DbyBQ5yIqNNMEswDgYD\nVR0PAQH/BAQDAgeAMAwGA1UdEwEB/wQCMAAwKwYDVR0jBCQwIoAgwtIj2w2ACLv2\naAz1Ao2p866BBwCuI82gbnXgi1LacSUwCgYIKoZIzj0EAwIDRwAwRAIgNe7n6Ord\n3975LSPhU567tCOxeXzSdCaKslektzKPYTYCIC5d+YbuOmKNA8vCKTQId5nv9rnj\nCKzclZvZrrzvond0\n-----END -----\n" signature:"0D\002 \037\214{\212\366\272\203~\261c~\250\004\325\277\310o\221\320\004\005i\234\265\372\373U\307_\246\310\034\002 o,:0\216}\267 \270\367\357\207\2722\255R\202g\233\344\352\364\350\367\037Z\330\022T\370\247 " > 
2020-04-19 13:45:50.034 UTC [chaincodeCmd] chaincodeInvokeOrQuery -> INFO 00a Chaincode invoke successful. result: status:200 
2020-04-19 13:45:50.034 UTC [main] main -> INFO 00b Exiting.....
===================== Invoke transaction on PEER0 on channel 'mychannel' is successful ===================== 

Installing chaincode on org2/peer3...
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer1.org2.example.com:7051
2020-04-19 13:45:50.087 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:45:50.087 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:45:50.087 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:45:50.087 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:45:50.162 UTC [golang-platform] getCodeFromFS -> DEBU 005 getCodeFromFS github.com/hyperledger/fabric/examples/chaincode/go/chaincode_example02
2020-04-19 13:45:50.338 UTC [golang-platform] func1 -> DEBU 006 Discarding GOROOT package fmt
2020-04-19 13:45:50.338 UTC [golang-platform] func1 -> DEBU 007 Discarding provided package github.com/hyperledger/fabric/core/chaincode/shim
2020-04-19 13:45:50.338 UTC [golang-platform] func1 -> DEBU 008 Discarding provided package github.com/hyperledger/fabric/protos/peer
2020-04-19 13:45:50.338 UTC [golang-platform] func1 -> DEBU 009 Discarding GOROOT package strconv
2020-04-19 13:45:50.338 UTC [golang-platform] GetDeploymentPayload -> DEBU 00a done
2020-04-19 13:45:50.339 UTC [msp/identity] Sign -> DEBU 00b Sign: plaintext: 0A8A070A5C08031A0C088EACF1F40510...5F74FD270000FFFFCEF44F9B002C0000 
2020-04-19 13:45:50.339 UTC [msp/identity] Sign -> DEBU 00c Sign: digest: DB10C73545B665FAEFEC92112F4955F50AB33819EFD9618B0B8BA07559ADB173 
2020-04-19 13:45:50.344 UTC [chaincodeCmd] install -> DEBU 00d Installed remotely response:<status:200 payload:"OK" > 
2020-04-19 13:45:50.344 UTC [main] main -> INFO 00e Exiting.....
===================== Chaincode is installed on remote peer PEER3 ===================== 

Querying chaincode on org2/peer3...
===================== Querying on PEER3 on channel 'mychannel'... ===================== 
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
CORE_PEER_TLS_KEY_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.key
CORE_PEER_LOCALMSPID=Org2MSP
CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
CORE_PEER_TLS_CERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/server.crt
CORE_PEER_TLS_ENABLED=true
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ID=cli
CORE_LOGGING_LEVEL=DEBUG
CORE_PEER_ADDRESS=peer1.org2.example.com:7051
Attempting to Query PEER3 ...3 secs

2020-04-19 13:45:53.403 UTC [msp] GetLocalMSP -> DEBU 001 Returning existing local MSP
2020-04-19 13:45:53.403 UTC [msp] GetDefaultSigningIdentity -> DEBU 002 Obtaining default signing identity
2020-04-19 13:45:53.403 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 003 Using default escc
2020-04-19 13:45:53.403 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 004 Using default vscc
2020-04-19 13:45:53.403 UTC [msp/identity] Sign -> DEBU 005 Sign: plaintext: 0A95070A6708031A0C0891ACF1F40510...6D7963631A0A0A0571756572790A0161 
2020-04-19 13:45:53.403 UTC [msp/identity] Sign -> DEBU 006 Sign: digest: 9505720C717FE1D02EE1F51E36404F2343A6BE909C4BC7145FC30E969F1ED8A0 
Query Result: 90
2020-04-19 13:46:20.044 UTC [main] main -> INFO 007 Exiting.....
===================== Query on PEER3 on channel 'mychannel' is successful ===================== 

===================== All GOOD, End-2-End execution completed ===================== 


 _____   _   _   ____            _____   ____    _____ 
| ____| | \ | | |  _ \          | ____| |___ \  | ____|
|  _|   |  \| | | | | |  _____  |  _|     __) | |  _|  
| |___  | |\  | | |_| | |_____| | |___   / __/  | |___ 
|_____| |_| \_| |____/          |_____| |_____| |_____|
```