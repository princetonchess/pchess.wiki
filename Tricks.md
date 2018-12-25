##### Table of Content

[dev environment](#dev_environment)

[tools](#tools)

# dev environment
## how to force git to remember username and password
putting these into ~/.netrc
```shell
$ cat ~/.netrc
machine github.com
login xxxx@gmail.com
password xxxx
```

## how to set window size of cygwin
```shell
echo -en "\e[8;60;160t";
```

# tools
## compare binary files
```shell
$ cmp -bl file1 file2
```
## convert to ascii files
``` shell
 for f in `ls *.pgn`; do   tof=`echo $f| sed s/cbover/cbr/g`;   echo "$f $tof"; iconv -t ASCII -c $f > $tof; done

```



