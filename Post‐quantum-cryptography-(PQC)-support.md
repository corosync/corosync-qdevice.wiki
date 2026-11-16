For full support of Post-quantum cryptography (PQC) it's required to have corosync-qdevice version at least 3.0.5 and system/NSS which supports PQC PKI. Older versions were using NSS API which was not compatible with new PQC type certificates.

## Running in pure PQC mode
This is simpler scenario. Both Qnetd and all clients (corosync-qdevice) will be using only PQC and no support for older methods (RSA). It's required to generate qnetd CA and server certificate and qdevice clients certificates.

### Manual steps to create PQC certificates
Both `corosync-qnetd-certutil` and `corosync-qdevice-net-certutil` now contains parameters `-k` and `-q` which configures what type of certificate should be created.

So to fully initialize both `corosync-qnetd` and `corosync-qdevice` use following steps (taken from `corosync-qdevice-net-certutil` usage):
- Initialize database on QNetd server by running `corosync-qnetd-certutil -i -k mldsa -q ml-dsa-65`
- Copy exported QNetd CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert.crt`) to every node
- On one of cluster node initialize database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`
- Generate certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n Cluster -k mldsa -q ml-dsa-65` (Cluster name must match cluster_name key in the corosync.conf)
- Copy exported CRQ to QNetd server
- On QNetd server sign and export cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -n Cluster`
- Copy exported CRT to node where certificate request was created
- Import certificate on node where certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-Cluster.crt`
- Copy output `qdevice-net-node.p12` to all other cluster nodes
- On all other nodes in cluster:
  - Init database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`
  - Import cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`

When running `corosync-device` with debug mode, you should see following in log:
```
debug   Using TLS channel protocol version: 0304, keaType: 8, keaGroup: 4588
debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
```

Sadly NSS provides no easy way to decode KeaType and keaGroup numbers but you can find them in the `/usr/include/nss3/sslt.h`.
- SSLKEAType - ssl_kea_ecdh = 4, ssl_kea_ecdh_hybrid = 8 (PQC)
- SSLNamedGroup - ssl_grp_ec_secp256r1 = 23, ssl_grp_kem_mlkem768x25519 = 4588 (PQC)

### Using `/etc/sysconfig` defaults
If you are using some higher level configuration tool (like pcs) or want to use quick-start mode of `corosync-qdevice-net-certutil` which doesn't support new parameters yet, you can change `/etc/sysconfig` files. So for `corosync-qnetd` uncomment and change following lines in `/etc/sysconfig/corosync-qnetd`:
```
#COROSYNC_QNETD_CERTUTIL_KEY_TYPE="mldsa"
#COROSYNC_QNETD_CERTUTIL_PARAMSET="ml-dsa-65"
```

and similarly for `corosync-qdevice`, change following lines in the file `/etc/sysconfig/corosync-qdevice`:
```
#COROSYNC_QDEVICE_NET_CERTUTIL_KEY_TYPE="mldsa"
#COROSYNC_QDEVICE_NET_CERTUTIL_PARAMSET="ml-dsa-65"
```

and you can now use quick-start mode `corosync-qdevice-net-certutil -Q -n ClusterName qnetd_ip nodes_ips`.

## Running in hybrid-PKI mode
In this mode, multiple CA and certificates are used. It can be various combinations, but we will focus on RSA for legacy clients and PQC for new clients.

This mode is not automated in quick-start mode so manual steps are needed (unchanged `/etc/sysconfig` files are expected, if you've made changes, please revert them first):
- Initialize database on QNetd server by running `corosync-qnetd-certutil -i` without any other parameters. This will initialize default RSA key
- Add another CA and server certificate by running `corosync-qnetd-certutil -I -C "QNet CA MLDSA" -S "QNetd Cert MLDSA" -k mldsa -q ml-dsa-65`
- Copy exported QNetd RSA CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert.crt`) to every legacy node
- Copy exported QNetd PQC CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert-"QNet CA MLDSA".crt`) to every new node
- On one of legacy cluster node:
  - initialize database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`
  - Generate certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n LegacyCluster` (LegacyCluster name must match cluster_name key in the corosync.conf)
  - Copy exported CRQ to QNetd server
  - On QNetd server sign and export cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -n LegacyCluster`
  - Copy exported CRT to node where certificate request was created
  - Import certificate on node where certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-LegacyCluster.crt`
  - Copy output `qdevice-net-node.p12` to all other legacy cluster nodes
  - On all other nodes in cluster:
    - Init database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`
    - Import cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`

- On one of new cluster node:
  - initialize database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert-"QNet CA MLDSA".crt`
  - Generate certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n NewCluster  -k mldsa -q ml-dsa-65` (NewCluster name must match cluster_name key in the corosync.conf)
  - Copy exported CRQ to QNetd server
  - On QNetd server sign and export cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -C "QNet CA MLDSA" -n NewCluster`
  - Copy exported CRT to node where certificate request was created
  - Import certificate on node where certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-NewCluster.crt`
  - Copy output `qdevice-net-node.p12` to all other new cluster nodes
  - On all other nodes in cluster:
    - Init database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert-"QNet CA MLDSA".crt`
    - Import cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`

As a last step, it's required to make `corosync-qnetd` use multiple server certificates. because by default only `QNetd Cert` is used. To do so, use `-S "cert_nickname=certificate"` parameter which can be used multiple times. It is worth noting, order IS important. 

Gemini TODO - please add explanation of how RSA/PQC ordering works. Please keep it simple, but techniclally correct.

To make change pernament, edit `/etc/sysconfig/corosync-qnetd` and set following line:
```
COROSYNC_QNETD_OPTIONS="-S 'cert_nickname=QNetd Cert MLDSA' -S 'cert_nickname=QNetd Cert'"
```

and you can start `corosync-qnetd` service.

When running `corosync-device` with debug mode, you should see following in log for new clients:
```
Nov 16 17:11:27 debug   Using TLS channel protocol version: 0304, keaType: 8, keaGroup: 4588
Nov 16 17:11:27 debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA MLDSA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
Nov 16 17:11:27 debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA MLDSA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
```

and following in debug log for old clients:
```
Nov 16 17:11:07 debug   Using TLS channel protocol version: 0304, keaType: 4, keaGroup: 23
Nov 16 17:11:07 debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA, Signature Algorithm: PKCS #1 SHA-256 With RSA Encryption, Public Key Algorithm: PKCS #1 RSA Encryption
Nov 16 17:11:07 debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA, Signature Algorithm: PKCS #1 SHA-256 With RSA Encryption, Public Key Algorithm: PKCS #1 RSA Encryption
```
