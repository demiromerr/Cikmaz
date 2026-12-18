![Çıkmaz](Feature.png)

# Çıkmaz · Ömer Demir
Android · 1.4.0 · Google Play internal testing · [demiromerr](https://github.com/demiromerr)

## One line, 250 puzzles
Trace every edge in one continuous stroke. A bridge forces you straight ahead. A double edge needs two passes. Which corner will you start from?

Play offline or invite a friend by name or player code. Each round gives both players the same freshly generated puzzle. The first correct solution wins the round. Win two rounds to take the match.

<img src="02_twins.png" width="31%" alt="Puzzle"> <img src="03_map.png" width="31%" alt="Level map"> <img src="08_match.png" width="31%" alt="Friend duel">

## Tek çizgi, 250 bulmaca
Tüm kenarları parmağını kaldırmadan çiz. Köprüde düz ilerle, çift çizgiden iki kez geç. Başlangıç köşeni dikkatli seç.

Çevrimdışı oynayabilir veya arkadaşını adıyla ya da oyuncu koduyla ekleyip düelloya davet edebilirsin. Her turda iki oyuncu için aynı yeni bulmaca üretilir. İlk doğru çözüm turu, iki tur kazanan maçı alır.

## Development · Geliştirme
Game design and development direction by Ömer Demir, with AI-assisted implementation. Android WebView · Java · JavaScript · Canvas.

The drawing loop schedules a frame only if none is pending. Several pointer events can therefore share a redraw.

Çizim sırası bekleyen bir kare varsa yeni bir kare istenmez. Böylece birden fazla dokunma hareketi tek çizimde ekrana yansıyabilir.

```js
function queuePaint() {
  if (!frame) frame = requestAnimationFrame(tick)
}
```

This repository contains a portfolio overview and a short code excerpt. The full game source is private.
