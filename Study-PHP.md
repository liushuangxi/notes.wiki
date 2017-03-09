1. Linux 换行符分割
<pre>
$data = preg_split('/[;\r\n]+/s', $data);
</pre>
2. Linux Tab符分割
<pre>
$line = str_replace("\t", "_", $line);
$line = explode("_", $line);
</pre>