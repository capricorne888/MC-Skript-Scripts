# Coupon System

<p align="center">
  <img src="http://checkthese.com/img/IMG_0160.PNG?3" alt="Capricorne888" width="200" height="200">
</p>

<p align="center">
  <a href="https://www.spigotmc.org/resources/skript.114544/"><img src="https://img.shields.io/badge/Skript-2.16.2-green.svg" alt="Skript Version"></a>
  <a href="https://papermc.io/"><img src="https://img.shields.io/badge/Paper-26.2-blue.svg" alt="Paper Version"></a>
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
</p>

A fully-featured coupon system for **PaperMC** servers built with **Skript 2.16.2**. Create, manage, and redeem coupon codes that execute one or more console commands — perfect for giveaways, events, and player rewards.

## Features

- ✅ **Multiple commands per coupon** — chain rewards separated by commas
- ✅ **Race-condition protected** — atomic claim prevents double-redemption
- ✅ **Auto-generated codes** — use `auto` to generate a random 8-character code
- ✅ **Expiration support** — set time-based expiry (hours, days, weeks) or `never`
- ✅ **Use limits** — unlimited or capped per-player usage
- ✅ **Smart reward messages** — auto-detects `/eco`, `/give`, `/xp` and formats output
- ✅ **Auto-cleanup** — expired coupons are removed every minute
- ✅ **OP notifications** — staff are alerted when coupons are removed

## Requirements

| Dependency | Version |
|---|---|
| [PaperMC](https://papermc.io/) | 26.2 |
| [Skript](https://www.spigotmc.org/resources/skript.4777/) | 2.16.2 |

> **Note:** The reward message parser recognizes `/eco give`, `/eco take`, `/give`, `/experience give`, and `/xp give`. Other commands execute normally but show the raw command in the reward message.

## Installation

1. Place the script file in your server's `plugins/Skript/scripts/` folder.
2. Restart the server or run `/sk reload coupon-system`.
3. Verify in the console that the script loaded without errors.

## Commands

| Command | Permission | Description |
|---|---|---|
| `/coupon <code>` | `coupon.use` | Redeem a coupon code |
| `/createcoupon <code\|auto> <type> <value> <expires> <command(s)>` | `coupon.create` | Create a new coupon |
| `/couponlist` | `coupon.view` | List all active coupons |
| `/couponinfo <code>` | `coupon.view` | Show details for a specific coupon |
| `/couponclaims <code>` | `coupon.view` | Show all players who claimed a coupon |
| `/deletecoupon <code>` | `coupon.delete` | Permanently delete a coupon |

## Usage

### Create a coupon

```
/createcoupon WELCOME100 uses 1 never /eco give %player% 100
```

Multiple rewards (wrap in quotes):

```
/createcoupon EVENT uses 5 7days "/eco give %player% 50, /give %player% diamond 1"
```

Auto-generated code:

```
/createcoupon auto uses unlimited never /give %player% bread 10
```

### Redeem a coupon

```
/coupon WELCOME100
```

### Parameters for `/createcoupon`

| Argument | Values | Description |
|---|---|---|
| `code` | 3–20 chars, or `auto` | The coupon code |
| `type` | `amount`, `uses`, `use` | Usage limit type |
| `value` | `unlimited`, `all`, or a number | Max uses (0 = unlimited) |
| `expires` | `never`, `none`, `0`, or a timespan (`13days`, `12hours`, `2weeks`) | When the coupon expires |
| `command(s)` | Any console command(s), comma-separated | What runs on redemption |

### Placeholder syntax in commands

| Placeholder | Replaced with |
|---|---|
| `%player%` | Player's name |
| `%%player%%` | Player's name (escaped variant) |
| `{player}` | Player's name (curly-brace variant) |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `coupon.use` | `true` | Allow redeeming coupons |
| `coupon.create` | `op` | Allow creating coupons |
| `coupon.view` | `op` | Allow viewing coupon lists/info/claims |
| `coupon.delete` | `op` | Allow deleting coupons |

## Storage

All data is stored in Skript variables under the `coupon::` and `couponlist::` namespaces. Data persists across restarts. No external database required.

## Troubleshooting

| Issue | Fix |
|---|---|
| Script fails to load | Ensure Skript 2.16.2 is installed and the file is in `plugins/Skript/scripts/` |
| `/eco` commands don't work | Install [EssentialsX](https://www.spigotmc.org/resources/essentialsx.1670/) or your preferred economy plugin |
| Coupon not showing in `/couponlist` | Check that the script reloaded cleanly; expired coupons are auto-removed |
| Race condition concerns | The claim is set before execution — no double-redemption is possible |

## License

MIT © Capricorne888   
