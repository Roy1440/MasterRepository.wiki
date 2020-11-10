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

```
# Makefile

# マクロ定義
CC	= g++
SRC		= $(wildcard *.cpp)
HEADS	= $(wildcard *.h)
CPPH	= $(wildcard *.cpp, *.h)
OBJS	= $(patsubst %.cpp, %.o, $(SRC))
DPNDS	= $(patsubst %.cpp, %.d. $(SRC))
CFLAGS  = -I/home/USRNAME/work/pthread 
LIBS	= -lpthread
PROGRAM	= main


# 生成規則部
$(PROGRAM): $(OBJS)
	$(CC) -o $@ $(OBJS) $(LIBS)

# サフィックスルール
.cpp.o:
	$(CC) $(CFLAGS) -c $<

# ファイル削除用ターゲット
.PHONY: clean
clean:
	$(RM) $(PROGRAM) $(OBJS)
```


動かない
```
# Makefile

# マクロ定義
CC	= g++
SRC		= $(wildcard *.cpp)
HEADS	= $(wildcard *.h)
CPPH	= $(wildcard *.cpp, *.h)
OBJS	= $(patsubst %.cpp, %.o, $(SRC))
DPNDS	= $(patsubst %.cpp, %.d, $(OBJS))
CFLAGS  = -g -MMD -MP
INCLUDES = -I /home/USR/work/pthread
LDFLAGS	= -l
LIBS	= pthread
PROGRAM	= main


# 生成規則部
$(PROGRAM)	:$(OBJS) $(LIBS)
	$(CC) -o $@ $(OBJS) $(LDFLAGS)

# サフィックスルール
%.o: %.cpp
	$(CC) $(CFLAGS) $(INCLUDES) -o $@ -c $<

# ファイル削除用ターゲット
.PHONY: clean
clean:
	$(RM) $(PROGRAM) $(OBJS)

-include $(DPNDS)

```
最終的にこのページを参考に動くようにした
> http://boysenberrypi.hatenadiary.jp/entry/2014/03/15/113703