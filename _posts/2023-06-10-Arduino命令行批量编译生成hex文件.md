---
layout: post
title: "Arduino命令行进行批量编译，批量生成.hex文件"
date: 2023-06-10
updated:
tags: [c++, windows]
categories: 技术
---

> 原文：[Arduino命令行进行批量编译，批量生成.hex文件](https://blog.csdn.net/deviancer/article/details/131139865)

## 实现目的

工作上遇到了一个问题，设备型号很多，有的时候改了一个公用的参数，就导致所有的型号对应的 Arduino 项目都要重新生成 `.hex` 文件，很麻烦。想到 VS 上有利用 cmd 直接运行编译，那么 cmd 应该也可以对 Arduino 进行编译，生成 `.hex` 文件。这样的话，无论是写批处理还是写个程序都很方便了！再也不用改个玩意儿，面对几十个 `.ino` 文件，一个一个重新编译然后导出 `.hex` 文件了。

参考文章：[Arduino命令行开发方法_arduino 命令行编译_ywueoei的博客-CSDN博客](https://blog.csdn.net/ywueoei/article/details/108973968)

## 问题

查了很多博客，发现都是在 cmd 里使用 `arduino` 命令或 `arduino_debug` 命令，但是我在自己的 Arduino 文件夹下并没有找到，只有 Arduino IDE 这个应用文件。

本人的 Arduino IDE 文件夹（版本 2.0.3）：

![本人的 Arduino IDE 文件夹（版本 2.0.3）](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-ide-2.0.3.png)

没有 `arduino` 和 `arduino_debug`，添加环境变量之后当然也没有用啦！最后发现原来是版本问题，在 1.8.5 的版本下，就有这俩应用程序了。（一开始也在怀疑会不会是这个问题……折腾了很久。）

Arduino 1.8.5：

![Arduino 1.8.5](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-1.8.5.png)

添加 Arduino.exe 目录到环境变量中：

![添加 Arduino.exe 目录到环境变量](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-preferences.png)

配置好环境之后，终于可以编译了，这里使用 1.8.5 编译 2.0.3 版本生成的 `.ino` 文件也是没有问题的。

![命令行编译输出](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-command-output.png)

当然，要生成 `.hex` 文件，还需要在 1.8.5 版本里更改 `preferences.txt` 文件。

![找到 preferences.txt 文件](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-build-path.png)

在最下面或者随便什么位置添加一行 `build.path=你需要生成的目录` 就可以了。

![在 preferences.txt 中添加 build.path](/assets/images/2023-06-10_Arduino命令行批量编译/arduino-hex-output.png)

## 案例

写了一个类，方法 `CommandStr` 会输出 `.hex` 文件所在的位置，比较粗糙，暂时还没有优化，只是将输出的 log 读取，然后寻找 `.hex` 文件存放的位置，假如之后有问题的话会优化一下。

原文中的示例代码按原样保留，仅整理了空格和缩进：

```cpp
// Author：dev_wang
// 使用之前必须安装 Arduino 1.8.5，保证根目录下存在 Arduino.exe 和 Arduino_debug.exe
// 添加 Arduino.exe 目录到环境变量中
// debug 详细参数见：https://github.com/arduino/Arduino/blob/master/build/shared/manpage.adoc
// 翻译参考文档：https://blog.csdn.net/ywueoei/article/details/108973968

#pragma once

#include <iostream>
#include <string>
#include <vector>
#include <sstream>
#include <istream>

class ArduinoCmdVerify
{
public:
    ArduinoCmdVerify(const string port, const string ino_path);
    ~ArduinoCmdVerify();
    string CommandStr();

private:
    string _MegaVerifyStr;
};

// 变动参数为端口和 ino 项目地址，放在构造函数里
ArduinoCmdVerify::ArduinoCmdVerify(const string port, const string ino_path)
{
    _MegaVerifyStr = "arduino_debug --useprogrammer --verbose-build --preserve-temp-files --board arduino:avr:mega --port " + port + " --verify " + ino_path;
}

ArduinoCmdVerify::~ArduinoCmdVerify()
{
}

// 控制台写入 ino，生成 hex 文件，返回生成 hex 的一行语句
string ArduinoCmdVerify::CommandStr()
{
    // 执行 cmd，利用 Arduino_debug 进行编译
    FILE* file;
    vector<string> sdata;
    char cmd[1024] = {0};
    char data[1024] = {0};

    memcpy(cmd, _MegaVerifyStr.c_str(), 200);
    if ((file = _popen(cmd, "r")) != NULL)
    {
        while (fgets(data, 1024, file) != NULL)
        {
            // cout << data << endl;
            sdata.push_back(data);
        }
        _pclose(file);
    }

    // 寻找 sdata 中带有 hex 的语句，因为最后会输出调用库的内容，hex 语句的位置不固定
    vector<string> hex_vec;
    for (auto str : sdata)
    {
        if (str.find(".hex") != std::string::npos)
        {
            hex_vec.push_back(str);
        }
    }

    // 提取出语句中的 .hex 文件路径
    stringstream ss(hex_vec[0]);
    vector<string> tokens;
    string token;
    while (getline(ss, token, '"'))
    {
        if (!token.empty())
        {
            tokens.push_back(token);
        }
    }

    // 将最后的 / 换成 \\，不然在批处理复制的时候会出问题
    tokens[tokens.size() - 2].replace(
        tokens[tokens.size() - 2].find_last_of("/"), 1, "\\"
    );

    std::cout << tokens[tokens.size() - 2] << std::endl;

    return tokens[tokens.size() - 2];
}
```

这样 2.0.3 的版本用来平时工作，1.8.5 专门用来编译，分工合作，也没出现什么问题。
