# 🏴‍☠️ KickZero Framework (v1.3.4)

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Maintainer](https://img.shields.io/badge/maintainer-Seymen%20S%C3%B6zen-orange)

**KickZero**, Kick.com platformu için geliştirilmiş, modüler ve tamamen asenkron bir chatbot framework'üdür. Geliştiricilere karmaşık WebSocket trafiğiyle uğraşmadan, hızlı ve güçlü botlar üretme imkanı sağlar.

---

## 🚀 Özellikler / Features

- **Asynchronous Engine:** `asyncio` ve `aiohttp` tabanlı, donma yapmayan hızlı yapı.
- **Multi-Channel Support:** Aynı anda birden fazla kanalı tek bir botla yönetme.
- **Easy Decoration:** `@bot.command`, `@bot.message` ve `@bot.timer_task` dekoratörleri ile kolay geliştirme.
- **Smart Context:** Mesajın yetki, renk ve içerik bilgilerine tek noktadan (`ctx`) erişim.
- **Reward Integration:** Kanal puanı (Reward) kullanımlarını anında yakalama.

---

## 📦 Kurulum / Installation

Terminalinize şu komutu yazarak okyanusa açılabilirsiniz:

```bash
pip install kickzero
```

---

## ⚡ Hızlı Başlangıç / Quick Start

```python
from kickzero import kickbot, message_context, points_context

bot = kickbot(
    user_name="BOT_ADINIZ",
    bearer_token="TOKEN_BURAYA",
    app_key="APP_KEY_BURAYA",
    prefix="!",
    framework_lang="tr"
)

bot.add_channel(name="kanal_adi", channel_id="111111", chat_id="222222")

@bot.command(name="ping")
async def ping(ctx: message_context):
    await ctx.reply("Pong! 🏓")

@bot.on_rewards_redemption()
async def odul(rctx: points_context):
    await rctx.reply(f"'{rctx.title}' ödülünü kullandın! 💎")

if __name__ == "__main__":
    bot.run()
```

Daha fazlası için [examples](https://github.com/SeymenSozen/KickZero/tree/main/examples) klasörüne bakabilirsiniz.

---

## 🔑 Gerekli Bilgiler / Required Values

| Bilgi | Nereden alınır? |
|---|---|
| `channel_id`, `chat_id` | `https://kick.com/api/v2/channels/KANAL_ADI` adresindeki `id` ve `chatroom.id` |
| `app_key` | Tarayıcıda bir Kick sohbeti açıkken Geliştirici Araçları → Network → WS: `wss://ws-us2.pusher.com/app/APP_KEY` |
| `bearer_token` | Bot hesabıyla girişliyken Geliştirici Araçları → Application → Cookies → `session_token` (`%7C` varsa `\|` ile değiştirin) |

> ⚠️ `bearer_token` bot hesabınıza tam erişim verir. Kimseyle paylaşmayın ve GitHub'a yüklemeyin.

---

## 📜 Değişiklikler / Changelog

Sürüm notları: [CHANGELOG.md](https://github.com/SeymenSozen/KickZero/blob/main/CHANGELOG.md)
