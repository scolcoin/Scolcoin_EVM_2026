# Scolcoin en macOS

## Compatibilidad

macOS moderno funciona con Geth en Intel de 64 bits y Apple Silicon/ARM64. macOS de 32 bits no es válido para Geth + Prysm ni staking; úsalo como cliente RPC ligero.

```bash
uname -m
```

`x86_64` significa Intel y `arm64` Apple Silicon.

## Binarios

Descarga desde <https://scolcoin.com/info/>:

```text
geth-darwin-amd64-1.17.10.tar.gz
geth-darwin-arm64-1.17.10.tar.gz
go1.27.4.darwin-amd64.tar.gz
go1.27.4.darwin-arm64.tar.gz
```

Verifica el hash:

```bash
shasum -a 256 geth-darwin-arm64-1.17.10.tar.gz
```

Publica y usa Prysm en macOS solo si existe un binario compatible y probado para esa versión. Para un validador permanente se recomienda Linux 64-bit.

## Herramientas de prueba

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git jq
```

Instala Docker Desktop para Mac si vas a usar la devnet.

## Devnet local

```bash
git clone <URL_DEL_REPOSITORIO_SCOLCOIN>
cd scolcoin/pos
docker compose up -d
docker compose ps
docker compose logs -f beacon-chain validator
```

La devnet es independiente de Mainnet. No uses la mnemónica de ejemplo para fondos reales.

## Mainnet desde Mac

```text
RPC URL: https://mainnet-rpc.scolcoin.com
Chain ID: 65450
Currency symbol: SCOL
Explorer: https://explorer.scolcoin.com
```

## Full node y staking

Un Mac de escritorio no es el destino recomendado para un validador 24/7. Usa un servidor Linux 64-bit con almacenamiento persistente, reloj sincronizado, backups de slashing protection y alertas. Consulta [04-servidores.md](04-servidores.md) y [05-staking-pos.md](05-staking-pos.md).

No guardes mnemonic en iCloud, correo, repositorio o capturas. No ejecutes la misma clave en Mac y VPS al mismo tiempo.
