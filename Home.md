# 下載java及教材
* 去nand2tetris找software
* 點文章中的download和this one
* 下載java

# 操作
* 在編譯器中找出hdl檔進行編輯
* 開java
* 點左上角的File
* 打開Load Script並找到測試檔tst，並運行(Load Chip是開晶片檔hdl)

# 使用nand2tetris需要java的環境

```
usertekiiMac:nand2tetris user$ ls

projects        tools

usertekiiMac:nand2tetris user$ cd tools

usertekiiMac:tools user$ ls

Assembler.bat           OS

Assembler.sh            TextComparer.bat

CPUEmulator.bat         TextComparer.sh

CPUEmulator.sh          VMEmulator.bat

HardwareSimulator.bat   VMEmulator.sh

HardwareSimulator.sh    bin

JackCompiler.bat        builtInChips

JackCompiler.sh         builtInVMCode

usertekiiMac:tools user$ chmod 777 HardwareSimulator.sh

usertekiiMac:tools user$ ./HardwareSimulator.sh

usertekiiMac:tools user$

```

git add -A
git commit -m "finish Not.hdl"
git push origin master
history(把前幾個指令列出)