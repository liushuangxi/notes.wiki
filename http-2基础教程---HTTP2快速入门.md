## 2.1 启动并运行

## 2.2 获取证书
### 2.2.1 使用在线证书生成器
https://www.sslchecker.com/csr/self_signed
### 2.2.2 自签名证书
<pre>
openssl genrsa -out key.pem 2048
openssl req -new -x509 -sha256 -key privkey.pem -out cert.pem -days 365 -subj "/CN=fake.example.org"
</pre>
### 2.2.3 Let's Encrypt

## 2.3 获取并运行你的第一个HTTP/2服务器
https://nghttp2.org/
<pre>
./nghttpd -v -d <webroot> <port> <key> <cert>
./nghttpd -v -d /usr/local/www 8443 \
    /etc/letsencrypt/live/yoursite.com/privkey.pem \
    /etc/letsencrypt/live/yoursite.com/cert.pem
</pre>
## 2.4 选择浏览器