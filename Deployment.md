# Step 1:

确保本机上安装了 OpenGL(>=3.3), Cmake(>=3.15) 以及Ninja.

# Step 2:

```
git clone https://github.com/KidomMoc/YahahaEngine.git
```

# Step 3:

按照 [Development 页面][1]的说明向框架内添加足够的内容。

[1]: https://github.com/KidomMoc/YahahaEngine/wiki/Development

# Step 4:

视情况修改根目录下的`CMakeLists.txt`文件。

# Step 5:

在根目录下新建一个`build`目录并切换到该目录中，执行如下指令：

```
cmake -G Ninja -D GAME_NAME=游戏名称 ..
ninja all
```

在`build`目录下的`bin`目录下找到

```
glew32.dll
glfw3.dll
游戏名称.exe
```

将其与游戏数据文件放入同一目录下运行即可。