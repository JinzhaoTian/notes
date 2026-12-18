`just` 是一个**命令运行器（command runner）**，其核心定位是**保存和运行项目特有命令的便捷方式**。

## 核心概念

`just` 的运作围绕两个简单概念：
- **`justfile`**：一个存放在项目中的配置文件，用来集中定义所有项目命令。
- **配方（recipe）**：`justfile` 中的每一条命名命令。其语法受 `make` 启发，但更加简洁和现代。

典型的 `justfile` 看起来像这样：
```just
# 构建主程序
build:
    cc *.c -o main

# 运行所有测试
test-all: build
    ./test --all

# 运行特定测试（可接受参数）
test TEST: build
    ./test --test {{TEST}}
```

之后，你就可以用 `just <配方名>` 来执行它，例如 `just test-all`，或者通过 `just -l` 列出所有可用命令。