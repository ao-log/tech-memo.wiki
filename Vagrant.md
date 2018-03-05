## 前提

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
$ sudo usermod -aG libvirtd ユーザ名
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


```
$ mkdir centos7 && cd centos7
```

Vagrant ファイルを生成。

```
$ vagrant init centos/7
```

仮想ゲストの起動。

```
$ vagrant up --provider=libvirt
```

仮想マシンへの接続。

```
$ vagrant ssh
```

```shell
# 稼働状況確認
$ vagrant status

# シャットダウン
$ vagrant halt
```

# Vagrantfile

```
# ポートのマッピング
config.vm.network "forwarded_port", guest: 80, host: 8080

# IPアドレスの固定
config.vm.network "private_network", ip: "192.168.33.10"

# リソース
config.vm.provider "libvirt" do |vb|
  vb.memory = "1024"
end
```

# Ansible でプロビジョニング

プロビジョニングで zsh をインストールする例。

```
├── Vagrantfile
└── provisioning
    ├── hosts
    └── site.yml
```

```
$ cat Vagrantfile 
# -*- mode: ruby -*-

Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"

  config.vm.network "private_network", ip: "192.168.33.30"

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "provisioning/site.yml"
    ansible.inventory_path = "provisioning/hosts"
    ansible.limit = 'all'
  end

  config.vm.provider "libvirt" do |vb|
    vb.memory = "1024"
  end
end

```

```
$ cat provisioning/hosts 
[vagrants]
192.168.33.30
```

```
$ cat provisioning/site.yml 
- hosts: vagrants
  sudo: true
  user: vagrant
  tasks:
    - name: install packages zsh
      yum: name=zsh update_cache=yes
```


# 参考

[KVM用仮想マシンをVagrantで手軽に作る](https://knowledge.sakura.ad.jp/2535/)

[AnsibleとVagrantで開発環境を構築する](https://knowledge.sakura.ad.jp/2882/)