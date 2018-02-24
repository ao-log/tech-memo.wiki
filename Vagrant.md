### 前提

Vagrant, VirtualBox をインストールしていること。
BIOS で仮想化支援機構を有効化しておくこと。

### 仮想イメージ

次のサイトから用途に合うものを探します。

https://app.vagrantup.com/boxes/search

例えば、CentOS 7 の場合。
https://app.vagrantup.com/centos/boxes/7

### CentOS 7 の仮想ゲスト作成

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

ダウンロードが遅かったので、wget したものを追加。
```
$ wget https://vagrantcloud.com/centos/boxes/7/versions/1801.02/providers/virtualbox.box
$ mv virtualbox.box centos7.box
$ vagrant box add centos/7 centos7.box
==> box: Box file was not detected as metadata. Adding it directly...
==> box: Adding box 'centos/7' (v0) for provider: 
    box: Unpacking necessary files from: file:///home/xxx/dev/vm/images/centos7.box
==> box: Successfully added box 'centos/7' (v0) for 'virtualbox'!
```

イメージを追加したあとに、もう一度 vagrant up。

```
$ vagrant up
```

対応中

$ sudo apt install qemu-kvm
$ sudo apt install libvirt-bin

usermod -aG libvirtd [ユーザ名]

https://knowledge.sakura.ad.jp/2535/
