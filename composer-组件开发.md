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