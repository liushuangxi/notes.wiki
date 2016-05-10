##开发
###composer.json
<pre>

{
    "name": "demo/demo",
    "description": "demo",
    "type": "library",
    "keywords": ["demo"],
    "time" : "2016-01-01",
    "authors": [
        {
            "name": "liushuangxi",
            "email": "729021170@163.com"
        }
    ],
    "support": {
        "email": "729021170@163.com"
    },
    "license": "proprietary",
    "autoload": {
        "psr-4": {
            "Demo\\": ["src"]
        }
    }
}
</pre>

##使用
###composer.json
<pre>
{
  "require":{
    "demo/demo": "dev-master"
  },
  "repositories": [
    {
      "type": "vcs",
      "url": "git@github.com:liushuangxi/public.git"
    }
  ]
}
</pre>
1. require: [参考](http://docs.phpcomposer.com/02-libraries.html#Branches)<br>
  说明： dev-master: 只更新master分支代码； *: 更新所有代码；
2. repositories: [参考](http://docs.phpcomposer.com/04-schema.html#repositories)<br>
  说明： type: 版本控制资源库； url: 资源链接地址；