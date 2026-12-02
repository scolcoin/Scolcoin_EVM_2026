# Staking y validadores PoS de Scolcoin

## Explicación sencilla

Un validador es un servidor que ayuda a ordenar y confirmar bloques. A cambio debe mantener su clave activa, estar sincronizado y actuar honestamente. Scolcoin usa Proof of Stake: el operador bloquea 32 SCOL por validador en el flujo de depósito aprobado y Prysm usa una clave de firma para participar.

La red actual arrancó con cuatro validadores génesis en VPS1–VPS4. Sus claves no deben copiarse a VPS5, VPS6, VPS7, un portátil o un segundo servidor.

## Antes de crear uno

1. Solicita aprobación del operador de la red.
2. Usa un equipo offline o dedicado y actualizado.
3. Prepara una dirección de retiro controlada por ti.
4. Guarda la mnemónica en papel o metal, en dos ubicaciones seguras.
5. Confirma la red Scolcoin y Chain ID `65450`; no uses Ethereum Mainnet.
6. Reserva 32 SCOL por validador y una pequeña cantidad para comisiones.

## Generar claves offline

Usa una versión aprobada del deposit CLI y verifica checksum/firma. Debe generar un keystore por validador y un `deposit_data*.json`.

```text
deposit new-mnemonic --num_validators 1 --chain scolcoin
```

La sintaxis exacta depende de la versión aprobada. Nunca pongas la mnemónica en el comando, historial, script, chat o repositorio. El `deposit_data*.json` no sustituye la mnemónica.

Parámetros de Scolcoin:

```text
chain: scolcoin
chain_id: 65450
amount: 32000000000 gwei = 32 SCOL
```

## Importar en Prysm

Copia únicamente los keystores cifrados al servidor asignado. No copies la mnemónica.

```bash
prysm-validator accounts import \
  --keys-dir=/var/lib/scolcoin/validator_keys \
  --wallet-dir=/var/lib/scolcoin/validator-wallet \
  --wallet-password-file=/etc/scolcoin/validator-password.txt \
  --config-file=/etc/scolcoin/config.yaml
```

Comprueba la cuenta:

```bash
prysm-validator accounts list \
  --wallet-dir=/var/lib/scolcoin/validator-wallet \
  --config-file=/etc/scolcoin/config.yaml
```

La guía oficial de Prysm exige una clave por cliente y conservar la protección contra slashing al migrar: <https://prysm.offchainlabs.com/docs/validators/import-keys/>.

## Depositar 32 SCOL

1. Abre MetaMask con `Scolcoin Mainnet`, Chain ID `65450`.
2. Verifica el contrato aprobado: `0x4242424242424242424242424242424242424242`.
3. Confirma que la dirección y el `deposit_data*.json` sean del mismo validador.
4. Envía 32 SCOL siguiendo el flujo aprobado por el operador.
5. Guarda el hash de la transacción.
6. Espera la inclusión y confirmaciones.
7. Comprueba que Beacon lo vea como depositado/activado antes de arrancar Validator.

No envíes 32 SCOL mediante una transferencia arbitraria si no existe una herramienta de depósito de Scolcoin revisada.

## Arrancar y verificar

```bash
sudo systemctl enable --now geth beacon-chain validator
systemctl is-active geth beacon-chain validator
curl -sS http://127.0.0.1:3500/eth/v1/node/syncing
curl -sS 'http://127.0.0.1:3500/eth/v1/beacon/states/head/validators?status=active_ongoing'
journalctl -u validator -f
```

## Anti-slashing

- Nunca arranques la misma clave en paralelo.
- Antes de migrar, detén el validator antiguo y copia la base de slashing protection.
- No restaures un backup antiguo sobre un estado más nuevo.
- No borres la wallet para resolver una alerta.
- Mantén backups cifrados y prueba una restauración aislada.
- El failover debe ser manual y documentado.
