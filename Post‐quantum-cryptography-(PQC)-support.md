For full support of Post-quantum cryptography (PQC), it is required to have
a corosync-qdevice version of at least 3.0.5 and a system/NSS that supports PQC PKI.
Older versions were using an NSS API which was not compatible with new PQC type certificates.

Note: While this guide focuses specifically on Post-Quantum Cryptography (PQC)
and standard RSA configurations, similar steps can be used to generate Elliptic Curve (EC)
certificates or RSA certificates with custom key lengths.

## Running in pure PQC mode
This is the simpler scenario. Both Qnetd and all clients (corosync-qdevice) will be
using only PQC, with no support for older methods (RSA). It is required to generate
a qnetd CA and server certificate, as well as qdevice client certificates.

### Manual steps to create PQC certificates
Both `corosync-qnetd-certutil` and `corosync-qdevice-net-certutil` now contain the
parameters `-k` and `-q`, which configure the type of certificate that should be created.

To fully initialize both `corosync-qnetd` and `corosync-qdevice`, use the following steps
(taken from `corosync-qdevice-net-certutil` usage):
- Initialize the database on the QNetd server by running `corosync-qnetd-certutil -i -k mldsa -q ml-dsa-65`.
- Copy the exported QNetd CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert.crt`) to every node.
- On one of the cluster nodes, initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`.
- Generate a certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n Cluster -k mldsa -q ml-dsa-65` (The cluster name must match the cluster_name key in corosync.conf).
- Copy the exported CRQ to the QNetd server.
- On the QNetd server, sign and export the cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -n Cluster`.
- Copy the exported CRT to the node where the certificate request was created.
- Import the certificate on the node where the certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-Cluster.crt`.
- Copy the output `qdevice-net-node.p12` to all other cluster nodes.
- On all other nodes in the cluster:
  - Initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`.
  - Import the cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`.

When running `corosync-qdevice` in debug mode, you should see the following in the log:
```
debug   Using TLS channel protocol version: 0304, keaType: 8, keaGroup: 4588
debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
```

NSS provides no easy way to decode KeaType and keaGroup numbers,
but you can find them in `/usr/include/nss3/sslt.h`.
- SSLKEAType - ssl_kea_ecdh = 4, ssl_kea_ecdh_hybrid = 8 (PQC)
- SSLNamedGroup - ssl_grp_ec_secp256r1 = 23, ssl_grp_kem_mlkem768x25519 = 4588 (PQC)

### Using `/etc/sysconfig` defaults
If you are using a higher-level configuration tool (like pcs) or want to use the
quick-start mode of `corosync-qdevice-net-certutil`, which doesn't support the new parameters
yet, you can change the `/etc/sysconfig` files. For `corosync-qnetd`, uncomment and change
the following lines in `/etc/sysconfig/corosync-qnetd`:
```
#COROSYNC_QNETD_CERTUTIL_KEY_TYPE="mldsa"
#COROSYNC_QNETD_CERTUTIL_PARAMSET="ml-dsa-65"
```

Similarly, for `corosync-qdevice`, change the following lines in `/etc/sysconfig/corosync-qdevice`:
```
#COROSYNC_QDEVICE_NET_CERTUTIL_KEY_TYPE="mldsa"
#COROSYNC_QDEVICE_NET_CERTUTIL_PARAMSET="ml-dsa-65"
```

You can now use the quick-start mode: `corosync-qdevice-net-certutil -Q -n ClusterName qnetd_ip nodes_ips`.

## Running in hybrid-PKI mode
In this mode, multiple CAs and certificates are used. This allows for various combinations,
but we will focus on RSA for legacy clients and PQC for new clients.

This mode is not automated in quick-start mode, so manual steps are required (unchanged `/etc/sysconfig` files are expected; if you have made changes, please revert them first):
- Initialize the database on the QNetd server by running `corosync-qnetd-certutil -i` without any other parameters. This will initialize the default RSA key.
- Add another CA and server certificate by running `corosync-qnetd-certutil -I -C "QNet CA MLDSA" -S "QNetd Cert MLDSA" -k mldsa -q ml-dsa-65`.
- Copy the exported QNetd RSA CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert.crt`) to every legacy node.
- Copy the exported QNetd PQC CA certificate (`/etc/corosync/qnetd/nssdb/qnetd-cacert-"QNet CA MLDSA".crt`) to every new node.
- On one of the legacy cluster nodes:
  - Initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`.
  - Generate a certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n LegacyCluster` (The LegacyCluster name must match the cluster_name key in corosync.conf).
  - Copy the exported CRQ to the QNetd server.
  - On the QNetd server, sign and export the cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -n LegacyCluster`.
  - Copy the exported CRT to the node where the certificate request was created.
  - Import the certificate on the node where the certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-LegacyCluster.crt`.
  - Copy the output `qdevice-net-node.p12` to all other legacy cluster nodes.
  - On all other nodes in the cluster:
    - Initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert.crt`.
    - Import the cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`.

- On one of the new cluster nodes:
  - Initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert-"QNet CA MLDSA".crt`.
  - Generate a certificate request: `/usr/sbin/corosync-qdevice-net-certutil -r -n NewCluster -k mldsa -q ml-dsa-65` (The NewCluster name must match the cluster_name key in corosync.conf).
  - Copy the exported CRQ to the QNetd server.
  - On the QNetd server, sign and export the cluster certificate by running `corosync-qnetd-certutil -s -c qdevice-net-node.crq -C "QNet CA MLDSA" -n NewCluster`.
  - Copy the exported CRT to the node where the certificate request was created.
  - Import the certificate on the node where the certificate request was created by running `/usr/sbin/corosync-qdevice-net-certutil -M -c cluster-NewCluster.crt`.
  - Copy the output `qdevice-net-node.p12` to all other new cluster nodes.
  - On all other nodes in the cluster:
    - Initialize the database by running `/usr/sbin/corosync-qdevice-net-certutil -i -c qnetd-cacert-"QNet CA MLDSA".crt`.
    - Import the cluster certificate and key: `/usr/sbin/corosync-qdevice-net-certutil -m -c qdevice-net-node.p12`.

As a last step, it is required to configure `corosync-qnetd` to use multiple server
certificates, because by default only `QNetd Cert` is used. To do so,
use the `-S "cert_nickname=certificate"` parameter, which can be used multiple times.
It is important to note that the order **does** matter.

### Why Certificate Order Matters
When a client connects to the QNetd server, the client advertises all the
cryptographic algorithms its underlying NSS library supports (e.g., both
ML-DSA and RSA). Crucially, standard TLS does *not* tell the server which
CAs the client actually has installed in its local trust database. 

Because the server sees the client supports both mathematical algorithms,
the server must decide which certificate to send. The server does this by
iterating through the `-S cert_nickname` parameters in the exact order they are defined
and choosing the first one that matches a mathematically supported algorithm.

If the RSA certificate is listed first, the server will send the RSA certificate
even to a new client that fully supports ML-DSA. Because that new client only
has the ML-DSA CA installed in its database, the connection will fail
with an untrusted issuer error.

By listing the strongest/preferred algorithm (ML-DSA) first, the server will
properly offer ML-DSA to modern clients. If a legacy client connects that
only understands RSA, the server will skip the ML-DSA certificate and correctly
fall back to the RSA certificate.

To make the change permanent, edit `/etc/sysconfig/corosync-qnetd` and set the following line:
```
COROSYNC_QNETD_OPTIONS="-S 'cert_nickname=QNetd Cert MLDSA' -S 'cert_nickname=QNetd Cert'"
```

You can now start the `corosync-qnetd` service.

When running `corosync-qdevice` in debug mode, you should see the following in the log for new clients:
```
Nov 16 17:11:27 debug   Using TLS channel protocol version: 0304, keaType: 8, keaGroup: 4588
Nov 16 17:11:27 debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA MLDSA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
Nov 16 17:11:27 debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA MLDSA, Signature Algorithm: ML-DSA-65, Public Key Algorithm: ML-DSA-65
```

And the following in the debug log for old clients:
```
Nov 16 17:11:07 debug   Using TLS channel protocol version: 0304, keaType: 4, keaGroup: 23
Nov 16 17:11:07 debug     Peer certificate Subject: CN=Qnetd Server, Issuer: CN=QNet CA, Signature Algorithm: PKCS #1 SHA-256 With RSA Encryption, Public Key Algorithm: PKCS #1 RSA Encryption
Nov 16 17:11:07 debug     Local certificate Subject: CN=ExampleCluster, Issuer: CN=QNet CA, Signature Algorithm: PKCS #1 SHA-256 With RSA Encryption, Public Key Algorithm: PKCS #1 RSA Encryption
```
