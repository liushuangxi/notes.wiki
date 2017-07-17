## static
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
etcd --name infraM 
  --initial-advertise-peer-urls http://ipM:2380
  --listen-peer-urls http://ipM:2380
  --listen-client-urls http://ipM:2379,http://127.0.0.1:2379
  --advertise-client-urls http://ipM:2379
  --initial-cluster-token etcd-cluster
  --initial-cluster infraM=http://ipM:2380,infra1=http://ipN:2380 ......
  --initial-cluster-state new
</pre>

## etcd discovery

## dns discovery