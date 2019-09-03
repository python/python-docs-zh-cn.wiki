# 翻译更新流程

翻译在 Transifex 提交之后，不会立刻更新到官网上，大致会经过以下几个流程：

1. 每隔 20min 自动从 Transifex 拉取最新的翻译到 $version-staging 的分支，并触发 Travis CI。
 
   Travis CI 的编译目前只检查格式错误，具体请参考对应的 `.travis.yml` 文件。

   注意：Travis CI 不负责将内容更新到网站上。

1. 同步到 $version-staging 分支时，会检查上一次同步触发的 CI 是否成功。如果成功，
   则会将内容同步到 $version 分支。

   以上过程由[脚本](https://gist.github.com/zhsj/a0bec1569da626f3f0862a27b60f9173)控制。

1. [docsbuild-scripts](https://github.com/python/docsbuild-scripts)
   脚本会拉取 $version 分支中的内容，并进行编译，输出 HTML 和其他格式，最后更新到官网上。

   官网的 HTML 文件每 3 小时更新一次，由 [cronjob](https://github.com/python/psf-salt/blob/master/salt/docs/init.sls)
   控制。