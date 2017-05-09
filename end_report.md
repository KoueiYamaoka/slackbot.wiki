# プログラムの終了を通知してくれる機能(テスト期間中)

### 前提条件
* 研究室内から使用すること
* ネットワークに接続されていること
    * windowsの場合: putty付属のplink.exeがインストールされていること
        * ここなどから(http://hp.vector.co.jp/authors/VA024651/PuTTYkj.html)
    * linuxの場合: ssh, sshpass がインストールされていること
        * `$ sudo apt-get install sshpass` 
* &yen; と &#92; は等価

## 使用方法
* 実行するスクリプトの最後に以下のコードを追記し，いつもどおり実行．
    * コード内の(username@slack) はslackでのユーザ名に変更 (ex: yamaoka)
    * コード内の(script name) は実行するスクリプト名に変更 (ex: test.m)

### windows
1. puttyがあるフォルダのパスを調べる
    * puttyフォルダを開き，アドレスバーを右クリックでアドレスをコピー
2. (path_to_putty)をコピーしたものに置き換える

```
cmd = '(path_to_putty)\plink.exe mmlab@172.16.0.196 -pw mmlabtest python3 endReport (username@slack) (script name)';
system(cmd);
```
* 例
```
cmd = 'C:\Users\Owner\Desktop\putty-0.67-ja20160306\plink.exe mmlab@172.16.0.196 -pw mmlabtest python3 endReport yamaoka test.m';
system(cmd);
```

### linux
```
 cmd = 'sshpass -p mmlabtest ssh mmlab@172.16.0.196 ''python3 ~/endReport (username@slack) (script name)''';
 system(cmd);                                                                                                                                                                                                                                  
```
* 例
```
 cmd = 'sshpass -p mmlabtest ssh mmlab@172.16.0.196 ''python3 ~/endReport yamaoka test.m''';
 system(cmd);                                                                                                                                                                                                                                  
```
