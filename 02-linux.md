# Scolcoin en Linux

## Compatibilidad y sincronización

La instalación productiva usa Linux x86_64 y Geth en modo `full`:

```bash
uname -m
getconf LONG_BIT
```

Se espera `x86_64` y `64`. Linux de 32 bits no debe utilizarse como validador ni servidor de producción; úsalo como cliente RPC ligero o migra a x86_64/ARM64 compatible.

Un full node descarga, valida y ejecuta la cadena localmente. Un equipo ligero consulta el RPC remoto y no puede validar ni proponer bloques.

## Binarios

Descarga de <https://scolcoin.com/info/> y verifica SHA-256:

```text
geth-linux-amd64-1.17.10.tar.gz
geth-linux-386-1.17.10.tar.gz
geth-linux-arm64-1.17.10.tar.gz
go1.27.4.linux-amd64.tar.gz
go1.27.4.linux-386.tar.gz
go1.27.4.linux-arm64.tar.gz
prysm-beacon-chain-v7.3.2-linux-amd64
prysm-validator-v7.3.2-linux-amd64
prysmctl-v7.3.2-linux-amd64
```

Los binarios 386 no son para staking de producción.

```bash
sha256sum geth-linux-amd64-1.17.10.tar.gz
```

## Paquetes base

```bash
sudo apt update
sudo apt install -y ca-certificates curl git jq gnupg ufw fail2ban chrony unzip
sudo systemctl enable --now chrony
```

## Devnet local

```bash
git clone <URL_DEL_REPOSITORIO_SCOLCOIN>
cd scolcoin/pos
docker compose up -d
docker compose ps
```

La composición de `pos/` es para desarrollo local. No copies sus claves ni su JWT a producción.

## Full node de producción

```bash
sudo adduser --system --group --home /var/lib/scolcoin scolcoin
sudo install -d -o scolcoin -g scolcoin /var/lib/scolcoin/geth
sudo install -d -o root -g root -m 0750 /etc/scolcoin
sudo cp genesis.json /etc/scolcoin/
sudo cp genesis.ssz config.yaml /etc/scolcoin/
sudo geth --datadir /var/lib/scolcoin/geth init /etc/scolcoin/genesis.json
```

Ejemplo conceptual de Geth:

```text
geth --datadir=/var/lib/scolcoin/geth \
  --networkid=65450 --syncmode=full --port=30303 \
  --http --http.addr=127.0.0.1 --http.port=8545 \
  --authrpc.addr=127.0.0.1 --authrpc.port=8551 \
  --authrpc.jwtsecret=/etc/scolcoin/jwt.hex
```

No reemplaces la unidad systemd de un VPS existente sin backup y revisión del datadir.

## Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <IP_ADMIN> to any port <PUERTO_SSH> proto tcp
sudo ufw allow 30303/tcp
sudo ufw allow 30303/udp
sudo ufw enable
```

No publiques `8545`, `8546`, `8551`, `3500`, `13500` ni `4000`. En VPS1–VPS7 el Beacon API local usa `3500`; en VPSjose usa `13500`. El RPC público debe usar Nginx/TLS, rate limiting y métodos restringidos.

## Verificación

```bash
systemctl is-active geth beacon-chain validator
curl -sS http://127.0.0.1:3500/eth/v1/node/syncing
df -h
free -h
```
