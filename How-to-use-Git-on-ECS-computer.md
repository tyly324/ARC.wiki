## Git的原理示意图

* 一般的云端存储分两部分：**云**、**本地终端**。以dropbox为例，它在你的本地电脑和云端存储有一模一样的文件，当联网时，只要有一方更改，另一方会立即更新，这保证了云及关联云的所有终端保持同步。

* 而Git在**云**和**本地终端**之间加了一个缓冲区，这里称之为**索引**。索引，顾名思义是所有文件的目录结构。如下图所示，左边是**本地**，中间是**索引**，右边是**云**。我们把从**云端**下载到**本地**的操作称之为克隆（clone）；把从**本地**编入**索引**的操作称之为交付（commit）；把**索引**传输到**云端**的操作称为推送（push/sync）。

 * Git的管理方式与dropbox之类网盘不同的是，它没有自动同步的概念，所有传输操作都要靠手动。_这种方式防止了文件被误操作的风险，也提供了溯源的能力。_

 * 未编入索引的文件，无法被push到云端

 * 要获取最新的云端数据，需执行clone操作

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/Screen%20Shot%202015-02-05%20at%2000.32.28.png)

## 从云端下载ARC工程文件到本地电脑

1.在桌面上右击选取Git Clone

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/1.png)

2.URL填[https://github.com/tyly324/ARC.git](https://github.com/tyly324/ARC.git)，directory填你想保存文件在电脑上的位置。点击OK

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/2.png)

3.传输过程中会显示此窗口，可能要等一分钟。待显示传输成功后，点击close（abort是放弃的意思，不要点）

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/3.png)

4.打开刚才保存的目录，可以看到ARC文件夹已经下载到本地

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/4.png)

## 编入本地索引

1.首先要把本地更改的文件编入索引。右键点击ARC文件夹，选择Git commit

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/5.png)

2.在上方框中填上对本次更改的描述（如：添加XX文件、对XX模块debug），这可以方便我们溯源历史文件。
下方的框中选择要更改的文件，比如这次我们要更改文件号名，实际操作是删除原文件，再添加一个新名称的文件。
点击OK

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/6.png)

3.对话框显示文件已被编入索引。若不需上传，点击close；若需上传，点击push
![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/7.png)

## 上传本地索引到云端

1.右键点击ARC文件夹，选择Git sync

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/8.png)

2.一般来说不需要改动其它选项，直接点击push。之后会跳出对话框，要求输入账号和密码

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/9.png)

3.传输成功后会显示以下信息，此时可到云端查看操作是否成功（此处‘test’文件已成功上传）

![](https://raw.githubusercontent.com/tyly324/ARC/master/Manual/Git%20Tutorial/10.png)
