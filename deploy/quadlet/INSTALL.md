# SaltGUI over TLS: Podman Quadlet pod on macvlan

```text
LAN ── <pod-ip>:443  ─▶ [pod: salt-master]  haproxy ──127.0.0.1:8000 (HTTP)──▶ salt-api + SaltGUI
       <pod-ip>:80   ─▶                     haproxy ──301──▶ https://
       <pod-ip>:4505/4506 ────────────────▶ salt-master
```

All containers in the pod share one network namespace, so HAProxy talks to salt-api over
loopback. On macvlan there is no port mapping (`PublishPort=` has no effect): anything
listening on a non-loopback address in the pod is reachable on the LAN. That is why
`salt-api.conf` binds salt-api to `127.0.0.1`.

Requirements: rootful Podman >= 5.0 (`.pod` units; macvlan needs root).

## Files

| File                                    | Install to                                         |
| :-------------------------------------- | :------------------------------------------------- |
| `macvlan.network`                       | `/etc/containers/systemd/`                         |
| `salt-master.pod`                       | `/etc/containers/systemd/`                         |
| `salt-master-app.container`                 | `/etc/containers/systemd/`                         |
| `salt-master-haproxy.container`         | `/etc/containers/systemd/`                         |
| `salt-master-{srv,keys,logs,config,3pfs}.volume` | `/etc/containers/systemd/`                |
| `haproxy.cfg`                           | `/etc/salt-haproxy/haproxy.cfg`                    |
| `salt-api.conf.example`                 | `salt-api.conf` in the `salt-master-config` volume |

Adjust the values marked `CHANGE ME` (NIC, subnets, pod IP/MAC, image, haproxy.cfg path).

## Install

```sh
install -m 0644 -t /etc/containers/systemd/ \
  macvlan.network salt-master.pod salt-master.container salt-master-haproxy.container \
  salt-master-{srv,keys,logs,config,3pfs}.volume
install -D -m 0644 haproxy.cfg /etc/salt-haproxy/haproxy.cfg

# EnvironmentFile= of salt-master.container must exist (it may be empty)
mkdir -p /etc/containers/systemd/salt-master
touch /etc/containers/systemd/salt-master/.env
chmod 0600 /etc/containers/systemd/salt-master/.env

systemctl daemon-reload

# create the config volume and put salt-api.conf into it
systemctl start salt-master-config-volume.service
install -m 0644 salt-api.conf.example \
  "$(podman volume inspect salt-master-config --format '{{.Mountpoint}}')/salt-api.conf"
```

Create the secrets, e.g. from 1Password:

```sh
op read 'op://<vault>/<item>/password' | podman secret create salt-api-pass -
# certificate (+ chain) followed by the private key
cat fullchain.pem privkey.pem | podman secret create saltgui-tls -
```

Start:

```sh
systemctl start salt-master-pod.service
```

## Rotating the certificate

```sh
cat fullchain.pem privkey.pem | podman secret create --replace saltgui-tls -
systemctl restart salt-master-haproxy.service
```

## Verify

```sh
# on the host
/usr/lib/systemd/system-generators/podman-system-generator --dryrun
# the containers share the pod's network namespace; the haproxy image ships busybox netstat
podman exec salt-master-haproxy netstat -ltn   # expect 127.0.0.1:8000, not 0.0.0.0:8000
```

From another machine on the LAN:

```sh
curl -sI http://<pod-ip>/                                  # 301 -> https://
curl -sk -H 'Accept: text/html' https://<pod-ip>/          # SaltGUI index.html
curl -sk https://<pod-ip>/login -d username=saltgui -d password=... -d eauth=pam
curl -m3 http://<pod-ip>:8000/                             # must fail
```

## Caveat: macvlan host isolation

The host itself cannot reach the pod's macvlan IP (and vice versa) unless you add a
macvlan shim interface on the host. Test from another machine, and keep this in mind if a
minion runs on the host itself.
