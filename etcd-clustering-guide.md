## [原文](https://coreos.com/etcd/docs/latest/op-guide/clustering.html)
## Static
<pre>
etcd 
--name infraM 
--initial-advertise-peer-urls http://ipM:2380
--listen-peer-urls http://ipM:2380
--advertise-client-urls http://ipM:2379
--listen-client-urls http://ipM:2379,http://127.0.0.1:2379
--initial-cluster-token etcd-cluster
--initial-cluster infraM=http://ipM:2380,infraN=http://ipN:2380 ......
--initial-cluster-state new
</pre>
* initial-advertise-peer-urls
    * infraM,infraN ......
    * list of this member's peer URLs to advertise to the rest of the cluster
* listen-peer-urls
    * list of URLs to listen on for peer traffic
* advertise-client-urls
    * list of this member's client URLs to advertise to the public
* listen-client-urls
    * list of URLs to listen on for client traffic
* initial-cluster-token
    * initial cluster token for the etcd cluster during bootstrap
* attentions
    * urls not be set localhost or default

### Self-signed certificates
<pre>
--client-cert-auth --trusted-ca-file=/path/to/ca-client.crt
--peer-client-cert-auth --peer-trusted-ca-file=ca-peer.crt
--cert-file=/path/to/infraM-client.crt --key-file=/path/to/infraM-client.key
--peer-cert-file=/path/to/infraM-peer.crt --peer-key-file=/path/to/infraM-peer.key
</pre>

### Automatic certificates
<pre>
--auto-tls
--peer-auto-tls
</pre>

### Error cases
* we have not included our new host in the list of enumerated nodes. If this is a new cluster, the node must be added to the list of initial cluster members
* we are attempting to map a node (infra0) on a different address (127.0.0.1:2380) than its enumerated address in the cluster list (10.0.1.10:2380). If this node is to listen on multiple addresses, all addresses must be reflected in the "initial-cluster" configuration directive
* If a peer is configured with a different set of configuration arguments and attempts to join this cluster, etcd will report a cluster ID mismatch will exit

## etcd discovery
### Custom etcd discovery service
<pre>
curl -X PUT https://myetcd.local/v2/keys/discovery/6c007a14875d53d9bf0ef5a6fc0257c817f0fb83/_config/size -d value=3

etcd 
--name infraM 
--initial-advertise-peer-urls http://ipM:2380
--listen-peer-urls http://ipM:2380
--listen-client-urls http://ipM:2379,http://127.0.0.1:2379
--advertise-client-urls http://ipM:2379
--discovery https://myetcd.local/v2/keys/discovery/6c007a14875d53d9bf0ef5a6fc0257c817f0fb83
</pre>

### Public etcd discovery service
<pre>
https://discovery.etcd.io/new

curl https://discovery.etcd.io/new?size=3 https://discovery.etcd.io/3e86b59982e49066c5d813af1c2e2579cbf573de
</pre>

## dns discovery
### Create DNS SRV records
### Bootstrap the etcd cluster using DNS

## Proxy
* When the --proxy flag is set, etcd runs in proxy mode. This proxy mode only supports the etcd v2 API; there are no plans to support the v3 API. Instead, for v3 API support, there will be a new proxy with enhanced features following the etcd 3.0 release.