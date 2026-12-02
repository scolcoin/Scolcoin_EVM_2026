# Servidores, binarios y sincronización

## Arquitectura actual

| Rol | Servidores | Modo |
|---|---|---|
| Validadores | VPS1–VPS4 | Geth full + Beacon + Validator |
| RPC público | VPS5 | Geth full + Beacon, sin claves |
| Semilla | VPS6 | Geth full + Beacon, sin claves |
| Explorador/estado | VPS7 | Geth full + Beacon + Blockscout |

## Full node frente a ligero

Los cuatro validadores, RPC, semilla y explorador son nodos `full`. Cada uno descarga y valida bloques, mantiene estado de ejecución y participa en la topología privada.

Un nodo ligero no descarga la cadena completa. Solo consume el RPC HTTPS y es apropiado para una laptop, un equipo de 32 bits o una aplicación web. No puede proponer bloques, validar el consenso ni hacer staking.

Para esta red no conviertas un validador a ligero para ahorrar disco: perderías disponibilidad y seguridad operacional.

## Binarios a publicar

Sube a <https://scolcoin.com/info/> los archivos descritos en [BINARIOS.md](BINARIOS.md). Los operadores deben descargar solo la arquitectura que corresponde a su servidor y verificar `SHA256SUMS-*.txt`.

Versiones alineadas con la infraestructura documentada:

```text
Go       1.27.4
Geth     1.17.10-stable
Prysm    v7.3.2
```

Antes de una actualización valida compatibilidad de `genesis.json`, `genesis.ssz`, `config.yaml`, forks y checksum. No mezcles versiones distintas entre validadores sin un plan coordinado.

## Instalación base Linux 64-bit

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y ca-certificates curl git jq gnupg ufw fail2ban chrony unzip apparmor auditd
sudo systemctl enable --now chrony fail2ban apparmor auditd
sudo adduser --system --group --home /var/lib/scolcoin scolcoin
sudo install -d -o scolcoin -g scolcoin /var/lib/scolcoin/geth
sudo install -d -o scolcoin -g scolcoin /var/lib/scolcoin/beacon
sudo install -d -o root -g root -m 0750 /etc/scolcoin
```

Instala los binarios verificados en `/usr/local/bin` y copia únicamente la configuración aprobada. El JWT debe tener permisos `0600` y nunca debe publicarse.

## Genesis e inicialización

```bash
sudo sha256sum /etc/scolcoin/genesis.json /etc/scolcoin/genesis.ssz /etc/scolcoin/config.yaml
sudo -u scolcoin geth --datadir /var/lib/scolcoin/geth init /etc/scolcoin/genesis.json
```

Los hashes oficiales de la red se mantienen en `VPS_INFRAESTRUCTURA_ESTADO.md` y `pos/README.md`.

## Servicio de ejecución

Ejemplo conceptual; en los VPS existentes usa las unidades ya revisadas:

```text
geth --datadir=/var/lib/scolcoin/geth --networkid=65450 \
  --syncmode=full --port=30303 --maxpeers=50 \
  --http --http.addr=127.0.0.1 --http.port=8545 \
  --authrpc.addr=127.0.0.1 --authrpc.port=8551 \
  --authrpc.jwtsecret=/etc/scolcoin/jwt.hex
```

El RPC público se publica solo mediante Nginx/TLS. `debug` y `txpool` deben quedar privados, nunca en el proxy público.

## Beacon y validator

```text
beacon-chain --genesis-state=/etc/scolcoin/genesis.ssz \
  --chain-config-file=/etc/scolcoin/config.yaml \
  --execution-endpoint=http://127.0.0.1:8551 \
  --jwt-secret=/etc/scolcoin/jwt.hex \
  --suggested-fee-recipient=0x5c3374e0e7A2A5110Ad8e13de4eF08624C7CC1C8
```

Para un nodo público nuevo, se recomienda descargar primero el estado mediante el checkpoint:

```bash
beacon-chain --checkpoint-sync-url=https://checkpoint.scolcoin.com \
  --chain-config-file=/etc/scolcoin/config.yaml \
  --execution-endpoint=http://127.0.0.1:8551 \
  --jwt-secret=/etc/scolcoin/jwt.hex
```

Como alternativa, descarga `https://checkpoint.scolcoin.com/genesis.ssz` y usa `--genesis-state`. El SHA-256 oficial del archivo es `a110f2f6120957211be917dcf3fde753ef7b67443eb051dbc51d38bb87e83aba`.

Los validadores usan wallet Prysm y claves únicas. Consulta [05-staking-pos.md](05-staking-pos.md).

## Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <IP_ADMIN> to any port <PUERTO_SSH> proto tcp
sudo ufw allow 30303/tcp
sudo ufw allow 30303/udp
sudo ufw allow 13000/tcp
sudo ufw allow 12000/udp
sudo ufw enable
```

No publiques `8545`, `8546`, `8551`, `3500`, `13500` ni `4000`. Autoriza un RPC privado únicamente desde IPs o redes internas explícitas; VPS1–VPS7 usan Beacon API local `3500` y VPSjose `13500`.

`checkpoint.scolcoin.com` es la excepción controlada: publica solo las lecturas Beacon necesarias para checkpoint sync mediante HTTPS. No publiques directamente los puertos `13500` ni `3500`.

## Verificación de sincronización

```bash
systemctl is-active geth beacon-chain validator
curl -sS http://127.0.0.1:3500/eth/v1/node/syncing
curl -sS -H 'Content-Type: application/json' \
  --data-raw '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}' \
  http://127.0.0.1:8545
```

`is_syncing=false`, `sync_distance=0` y `el_offline=false` indican que el nodo está alineado. El explorador público puede tardar unos segundos adicionales en indexar el último bloque.

## Backups y actualizaciones

Respalda genesis, configuración, JWT, wallet y base de slashing de forma cifrada. Antes de actualizar:

1. lee las notas oficiales;
2. confirma que los cuatro validadores estén identificados;
3. guarda hashes y versiones actuales;
4. actualiza un nodo no validador primero;
5. actualiza validadores de forma escalonada;
6. comprueba attestation, peers, head y logs.
