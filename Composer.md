## 修改 composer 的全局配置文件
<pre>
composer config -g repo.packagist composer https://packagist.phpcomposer.com
</pre>

## 修改当前项目的 composer.json 配置文件
<pre>
cd /path/to/project

composer config repo.packagist composer https://packagist.phpcomposer.com

vim composer.json

"repositories": {
    "packagist": {
        "type": "composer",
        "url": "https://packagist.phpcomposer.com"
    }
}
</pre>
