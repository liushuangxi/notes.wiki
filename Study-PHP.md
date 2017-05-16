1. Linux 换行符分割
<pre>
$data = preg_split('/[;\r\n]+/s', $data);
</pre>
2. Linux Tab符分割
<pre>
$line = str_replace("\t", "_", $line);
$line = explode("_", $line);
</pre>
3. 过滤中文
<pre>
@preg_match_all('/[\x{4e00}-\x{9fff}]+/u', $text, $matches);
$text = @join('', $matches[0]);
</pre>