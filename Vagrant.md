## 前提

* Vagrant, KVM をインストールしていること。
* CPU が仮想化支援機能に対応していること。
* BIOS で仮想化支援機能を有効化しておくこと。

## 当記事で検証した環境

* elementary OS 0.4.1 Loki (16.04.1-Ubuntu)

## 準備

Vagrant は仮想化ソフトとしてデフォルトで VirtualBox を使用します。
ただし、OS のパッケージマネージャでインストールしたものを使うと、仮想ゲスト起動時にホスト OS がフリーズしました。
VirtualBox のバージョンを上げる手もありますが、ここでは KVM を採用します。

#### KVM

関連パッケージのインストール。

```
$ sudo apt install qemu-kvm
$ sudo apt install libvirt-bin
$ sudo apt install libvirt-dev
```

Vagrant を利用するユーザを libvirtd グループに属させます。

```
$ sudo usermod -aG libvirtd [ユーザ名]
```


#### Vagrant

ubuntu のパッケージマネージャのものではなく、こちらで公開されているものをインストールして使います。

https://www.vagrantup.com/downloads.html

理由は vagrant plugin コマンドが失敗したため。

##### プラグイン追加

```shell
# libvirt 用。
$ vagrant plugin install vagrant-libvirt

# box を libvirt に変換する用途。
$ vagrant plugin install vagrant-mutate

# スナップショット用
$ vagrant plugin install sahara
```

### 仮想イメージ

次のサイトから用途に合うものを探します。

https://app.vagrantup.com/boxes/search

例えば、CentOS 7 の場合はこちら。

https://app.vagrantup.com/centos/boxes/7

wget します。

```
$ wget https://vagrantcloud.com/centos/boxes/7/versions/1801.02/providers/virtualbox.box
$ mv virtualbox.box centos7.box
$ vagrant box add centos/7 centos7.box
==> box: Box file was not detected as metadata. Adding it directly...
==> box: Adding box 'centos/7' (v0) for provider: 
    box: Unpacking necessary files from: file:///home/xxx/dev/vm/images/centos7.box
==> box: Successfully added box 'centos/7' (v0) for 'virtualbox'!
```

```
$ vagrant mutate centos/7 --input_provider virtualbox libvirt
```




```
$ mkdir centos7 && cd centos7
```

Vagrant ファイルを生成。

```
$ vagrant init centos/7
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
```

仮想ゲストの起動。

```
$ vagrant up
```




イメージを追加したあとに、もう一度 vagrant up。

```
$ vagrant up
```


[参考:KVM用仮想マシンをVagrantで手軽に作る](https://knowledge.sakura.ad.jp/2535/)
