Yesterday, I got following **weird syslog** when do "`sudo journalctl -f`":

```
......
4月 08 17:00:19 badash-linux-6 server[9058]: [160B blob data]
4月 08 17:00:29 badash-linux-6 server[9058]: [160B blob data]
4月 08 17:00:39 badash-linux-6 server[9058]: [160B blob data]
4月 08 20:28:53 badash-linux-6 server[23260]: [16.6K blob data]
4月 08 20:29:03 badash-linux-6 server[23260]: [160B blob data]
4月 08 20:29:03 badash-linux-6 server[23260]: [20.7K blob data]
4月 08 20:29:13 badash-linux-6 server[23260]: [160B blob data]
4月 08 20:29:13 badash-linux-6 server[23260]: [20.2K blob data]
4月 08 20:29:23 badash-linux-6 server[23260]: [160B blob data]
4月 08 20:29:23 badash-linux-6 server[23260]: [18.2K blob data]
4月 08 20:29:33 badash-linux-6 server[23260]: [160B blob data]
4月 08 20:29:33 badash-linux-6 server[23260]: [22.9K blob data]

4月 08 20:29:43 badash-linux-6 server[23260]: [160B blob data]
......
```

What about the "**blob data**"? As literal meaning, maybe some string not normal to print, but what's string?

Firstly, I try to check by "`sudo strace -T -tt -e trace=all -s 10000 -p 23260`" but not work, nothing got.

After check doc, by the command "`sudo journalctl -af`", syslog print all strings and found some strings is abnormality as follows:

```
......
4月 08 17:00:19 badash-linux-6 server[23260]:  "Apn": "^W^R","Messages"......
......
```

So, I can conclude something wrong in code design and got it.