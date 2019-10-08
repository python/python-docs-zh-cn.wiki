# 翻译更新流程

翻译在 Transifex 提交之后，不会立刻更新到官网上，大致会经过以下几个流程：

1. [Github Actions](https://github.com/python/python-docs-zh-cn/actions) 定时从 Transifex 拉取翻译，
   并推送到 $version 分支。

   更新时，会尝试
   [编译](https://github.com/python/python-docs-zh-cn/blob/master/.github/actions/update/entrypoint.sh)
   翻译的内容。只有编译时没有报错，才会推送翻译到 Git 仓库中。

   目前更新频率为每小时一次。

   注意：Github Actions 不负责将内容更新到网站上。

1. [docsbuild-scripts](https://github.com/python/docsbuild-scripts)
   脚本会拉取 $version 分支中的内容，并进行编译，输出 HTML 和其他格式，最后更新到官网上。

   官网的 HTML 文件每 3 小时更新一次，由 [cronjob](https://github.com/python/psf-salt/blob/master/salt/docs/init.sls)
   控制。