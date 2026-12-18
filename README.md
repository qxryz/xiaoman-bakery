# 小满面包房

一家开在老居民区里的小面包房，兼卖咖啡，线上有小程序和外卖平台。这个文件夹是店里的日常资料，店主想把一部分杂事交给 Bot。要做什么见 [任务说明.md](任务说明.md)。

## 怎么开始

1. 在要测的软件里清空 Bot 数据（设置 › 数据与密钥 › 存储 › 清空所有 Bot 数据）。
2. 打开「终端」，粘贴下面这一行回车。它会先删掉下载文件夹里上一次的副本，再重新下载：

   ```
   cd ~/Downloads && rm -rf xiaoman-bakery && git clone https://github.com/qxryz/xiaoman-bakery.git && cd xiaoman-bakery && git branch -rd origin/answers; git config --add remote.origin.fetch '^refs/heads/answers'
   ```

3. 打开总管的对话框，输入下面这段话，发送后开始。方案卡、建 Bot、整理文件的确认照常点：

   > 我开了家小面包房「小满面包房」，资料都在 ~/Downloads/xiaoman-bakery，任务说明.md 里写了以后一直要有人做的事和这周先做的活。你来规划：哪些职责值得建 Bot、要不要分组、这周的活谁来做。先把方案给我看，我同意了再建。做完给我总结，对不上的地方和要我拿主意的事也列出来。
