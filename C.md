## マルチスレッド制御
```
#include        <pthread.h>
```
> http://www.ncad.co.jp/~komata/c-kouza28.htm
> https://aeroastro.sd.tmu.ac.jp/hydrodynamics/main/colums/CPP/pthread.html

## Sleep系関数　Linux
> http://linuxc.info/time/time6.html

## コンパイル

> cc main.c -o main -lpthread

> g++ -o main main.cpp  MultiThreadIf.cpp StartupThread.cpp -I /home/USERNAME/work/pthread -lpthread

> http://www.ysr.net.it-chiba.ac.jp/data/cc.html

- 定義されていない参照
  - リンクしているか確認

## Makefile

> http://www.unixuser.org/~euske/doc/makefile/

インクルードファイル依存関係解決
> http://auewe.hatenablog.com/entry/2017/02/08/195625