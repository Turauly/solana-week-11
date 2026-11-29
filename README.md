# Неделя 11 · AMM и концентрированная ликвидность

Сквозной проект «Liquidity Vault». На этой неделе — свои тестовые токены, свой **CLMM-пул Raydium
в devnet** и ручная позиция, чтобы в пуле появилась ликвидность. Пул понадобится vault на неделях 12–13.

## Что сделано

Скрипты на основе официального [raydium-sdk-V2-demo](https://github.com/raydium-io/raydium-sdk-V2-demo) (раздел clmm), настроенные на devnet:

| Шаг | Скрипт |
|---|---|
| 1. Тестовые SOL | https://faucet.solana.com или `scripts/get-devnet-sol.sh` |
| 2. Два своих токена, выпустить себе | [`scripts/w11_create_tokens.ts`](scripts/w11_create_tokens.ts) |
| 3. CLMM-пул A/B с начальной ценой | [`scripts/w11_create_pool.ts`](scripts/w11_create_pool.ts) `--price 1` |
| 4. Ручная позиция вокруг цены | [`scripts/w11_open_manual_position.ts`](scripts/w11_open_manual_position.ts) `--range 10 --amount 20000` |

## Адреса в devnet

| Что | Адрес |
|---|---|
| Токен A | [`BKYCbWsRhUqUBescSoGn2dJ3nJTffJpvcqr1DRue13z8`](https://explorer.solana.com/address/BKYCbWsRhUqUBescSoGn2dJ3nJTffJpvcqr1DRue13z8?cluster=devnet) |
| Токен B | [`6SKfqkkpFgDquYESaZWgHHTDuxySmL2SX7j8JaswtUsE`](https://explorer.solana.com/address/6SKfqkkpFgDquYESaZWgHHTDuxySmL2SX7j8JaswtUsE?cluster=devnet) |
| CLMM-пул (комиссия 0.25%, tickSpacing 60) | [`CSWmAwNr5t2qd3G4tBmXspPZ2dHjb6GsytyQFwBtS7SQ`](https://explorer.solana.com/address/CSWmAwNr5t2qd3G4tBmXspPZ2dHjb6GsytyQFwBtS7SQ?cluster=devnet) |
| Ручная позиция (NFT) | [`4iKqRhfyPUYza8tReamp6EsS1hHU92EMsQrVWLg6759g`](https://explorer.solana.com/address/4iKqRhfyPUYza8tReamp6EsS1hHU92EMsQrVWLg6759g?cluster=devnet) |
| Создание пула | [v7CZ3A…](https://explorer.solana.com/tx/v7CZ3ALeWcxDvR6n7Td9DkFS3nAp6XBuSDFRoBmWVoc2Ut4vP4trDTM8EzCEQhzcs77rXyKaCYDK9qtnHwXzz5L?cluster=devnet) |
| Открытие позиции | [j7sYoc…](https://explorer.solana.com/tx/j7sYocFY16aUk5pT8S7bDPK2xb8fyEqqcKLBHrfzCeMeuwpb6eiFE3RzTPMTHZnf2zFvceSMR7E3KVpD6UxQG8h?cluster=devnet) |
| Программа Raydium CLMM (devnet) | [`DRayAUgENGQBKVaX8owNhgzkEDyoHTGVEGHVJT1E9pfH`](https://explorer.solana.com/address/DRayAUgENGQBKVaX8owNhgzkEDyoHTGVEGHVJT1E9pfH?cluster=devnet) |

## Цена и диапазон

- **Текущая цена пула:** 1.0 (начальная). Raydium упорядочивает токены по адресу: здесь token0 = B, token1 = A, поэтому цена выражена как «A за 1 B».
- **Диапазон ручной позиции:** ±10% → 0.8976 … 1.0942 (тики −1080 … 900), внесено 20 000 A.
- **Почему так:** цена тестового пула двигается только от наших обменов, поэтому ±10% хватает, чтобы позиция оставалась в диапазоне на всех демо-обменах недель 12–13, и при этом ликвидность намного концентрированнее, чем «от 0 до ∞». Тики выровнены по tickSpacing = 60.

## Простой AMM vs CLMM — пример из методички

Пул 100 SOL / 10 000 USDC, продаём 10 SOL: `x·y = k` → USDC останется 10 000 × 100 / 110 ≈ 9 091 → получаем ≈ 909 USDC, а не 1 000 (price impact). В CLMM та же сумма, сосредоточенная в узком диапазоне, даёт гораздо больше ликвидности около цены → меньше price impact и больше комиссий провайдеру.

## Проверьте себя

**Чем CLMM отличается от простого пула?** В простом пуле ликвидность размазана по всем ценам от 0 до ∞; в CLMM провайдер выбирает диапазон, и все его деньги работают только там — больше комиссий с той же суммы.

**Что происходит с позицией, когда цена выходит за диапазон?** Позиция целиком переходит в один токен и перестаёт участвовать в обменах и зарабатывать, пока цена не вернётся или диапазон не передвинут.

**Почему узкий диапазон зарабатывает больше, но требует внимания?** Та же сумма даёт больше ликвидности на каждом тике → бо́льшая доля комиссий. Но цена чаще выходит из узкого диапазона → нужно чаще переставлять позицию.

## Как запустить

Сборка — в WSL Ubuntu (Anchor под Windows работает плохо). Инструменты: Rust, Solana CLI 2.1.21, Anchor CLI 0.31.1, Node 22.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
sh -c "$(curl -sSfL https://release.anza.xyz/v2.1.21/install)"
cargo install --git https://github.com/coral-xyz/anchor --tag v0.31.1 anchor-cli --locked
solana-keygen new -o ~/.config/solana/id.json   # кошелёк живёт в WSL, не в репозитории
solana config set --url devnet
```

```bash
npm install
anchor build
anchor test                                   # тесты на локальном валидаторе
anchor deploy --provider.cluster devnet       # деплой в devnet (нужно ~2.5 devnet SOL)
```

Devnet SOL: https://faucet.solana.com (вход через GitHub поднимает лимит) или `bash scripts/get-devnet-sol.sh`.

> Если `anchor build` ругается на `edition2024`: lock-файл должен быть собран под rustc 1.79
> (platform-tools Solana 2.1): `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo generate-lockfile && cargo update -p blake3 --precise 1.5.5`.

Ключи и seed-фразы в репозиторий не попадают (`.gitignore`). Работаем только в localnet / devnet.
