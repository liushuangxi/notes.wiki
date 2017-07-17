## Static
<pre>
--initial-cluster infraM=http://ipM:2380,infraN=http://ipN:2380 ......
--initial-cluster-state new
</pre>
* initial-advertise-peer-urls
    * infraM,infraN ......

* initial-cluster-token
* listen-client-urls
* advertise-client-urls
    * 不要设置成localhost或默认
<pre>
etcd 
--name infraM 
--initial-advertise-peer-urls http://ipM:2380
--listen-peer-urls http://ipM:2380
--advertise-client-urls http://ipM:2379
--listen-client-urls http://ipM:2379,http://127.0.0.1:2379
--initial-cluster-token etcd-cluster
--initial-cluster infraM=http://ipM:2380,infra1=http://ipN:2380 ......
--initial-cluster-state new
</pre>

### Self-signed certificates
<pre>
--client-cert-auth --trusted-ca-file=/path/to/ca-client.crt
--cert-file=/path/to/infraM-client.crt --key-file=/path/to/infraM-client.key
--peer-client-cert-auth --peer-trusted-ca-file=ca-peer.crt
--peer-cert-file=/path/to/infraM-peer.crt --peer-key-file=/path/to/infraM-peer.key
</pre>

### Automatic certificates
<pre>
--auto-tls
--peer-auto-tls
</pre>

## etcd discovery

## dns discovery