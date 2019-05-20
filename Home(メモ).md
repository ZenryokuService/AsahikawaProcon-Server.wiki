# Welcome to the AsahikawaProcon-Server *on ZenryokuService* wiki!
### caution
This page is forked by *ZenryokuService*.

<*command flow*>
send 1.*"gr\r\n"*            = GetReady 
send 2.*"lu" or "wl" etc...* = Control Command 
send 3.*"#"*                 = send finish user turn.

*U16プログラミングコンテスト*で使用するCHaserServerへ接続するJavaクライアント作成中、送信するコマンドは以下の手順で送信する必要がある
1.*"gr\r\n"*=GetReady
2.*"lu"*などの操作コマンド
3.*"#"*おそらくターン終了のコマンド