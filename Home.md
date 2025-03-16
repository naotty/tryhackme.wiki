# ポートスキャン
```bash
$ nmap -sV -Pn -oN nmap.txt -v $IP
```

# リバースシェルの待ち受け
```bash
$ nc -lnvp 1234
```

# ファイル検索
```bash
$ find / -name hoge.txt
```