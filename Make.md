
## Makefile
使い方サイト
> https://www.ecoop.net/coop/translated/GNUMake3.77/make_toc.jp.html



## CentOSで実行確認できたMakefile
参考サイト
> http://www.unixuser.org/~euske/doc/makefile/

インクルードファイル依存関係解決
> http://auewe.hatenablog.com/entry/2017/02/08/195625
```
# Makefile

# マクロ定義
CC      = g++
CFLAGS  = -g -MMD -MP
LDFLAGS = -lpthread
LIBS    = 
INCLUDE = -I .
SRC_DIR = ./src
OBJ_DIR = ./build
SOURCES = $(shell ls $(SRC_DIR)/*.cpp) 
OBJS    = $(subst $(SRC_DIR),$(OBJ_DIR), $(SOURCES:.cpp=.o))
TARGET  = Server
DEPENDS = $(OBJS:.o=.d)

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) -o $@ $(OBJS) $(LDFLAGS)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp 
	@if [ ! -d $(OBJ_DIR) ]; \
		then echo "mkdir -p $(OBJ_DIR)"; mkdir -p $(OBJ_DIR); \
		fi
	$(CC) $(CFLAGS) $(INCLUDE) -o $@ -c $< 

clean:
	$(RM) $(OBJS) $(TARGET) $(DEPENDS)

-include $(DEPENDS)

.PHONY: all clean
```

## WindowsでMakefileを動かす
- Make for windowsからダウンロード
  - Complete package, except sourcesからダウンロード
> http://gnuwin32.sourceforge.net/packages/make.htm

上記のMakefileはWindoesでは動かなかったので以下のMakefileで動くようにした

Windows10でも動作できたMakefile
- SHELL(command)関数を使うとうまくいかない。commandで実行させる処理によってできないやつがある？(echoはできるがlsは無理だった)
- 条件分岐はとりあえずコメントアウトした(！の使い方が間違えていると怒られた)
```
# Makefile

# マクロ定義
CC      = g++
CFLAGS  = -g -MMD -MP
LDFLAGS = 
LIBS    = 
INCLUDE = -I .
SRC_DIR = ./src
OBJ_DIR = ./build
SOURCES = $(wildcard $(SRC_DIR)/*.cpp)
OBJS    = $(subst $(SRC_DIR),$(OBJ_DIR), $(SOURCES:.cpp=.o))
TARGET  = main
DEPENDS = $(OBJS:.o=.d)

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) -o $@ $(OBJS) $(LDFLAGS)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp 
#	@if [ ! -d $(OBJ_DIR) ]; \
#		then echo "mkdir -p $(OBJ_DIR)"; mkdir -p $(OBJ_DIR); \
#		fi
	$(CC) $(CFLAGS) $(INCLUDE) -o $@ -c $< 

clean:
	$(RM) $(OBJS) $(TARGET) $(DEPENDS)

-include $(DEPENDS)

.PHONY: all clean
```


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