# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T20:07:34.434142+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0134` n `13`; crypto_alt avg `0.0178` n `240`; crypto_major avg `0.0652` n `8`; equity avg `-0.118` n `206`; fx avg `-0.0033` n `6`; index avg `-0.0138` n `27`; metal avg `-0.0448` n `21`; unknown avg `0.7933` n `1465`
- 1h: commodity avg `-0.0458` n `13`; crypto_alt avg `0.0804` n `240`; crypto_major avg `0.1008` n `8`; equity avg `-0.3447` n `206`; fx avg `-0.0062` n `6`; index avg `-0.0337` n `27`; metal avg `-0.1223` n `21`; unknown avg `0.116` n `1463`
- 4h: commodity avg `-0.1765` n `13`; crypto_alt avg `-1.3136` n `240`; crypto_major avg `-0.87` n `8`; equity avg `-0.804` n `206`; fx avg `-0.029` n `6`; index avg `-0.0934` n `27`; metal avg `-0.1554` n `21`; unknown avg `48.3795` n `1449`
- 24h: commodity avg `-0.7564` n `13`; crypto_alt avg `1.0268` n `240`; crypto_major avg `0.152` n `8`; equity avg `-1.2721` n `206`; fx avg `-0.0732` n `6`; index avg `-0.1503` n `27`; metal avg `-0.2239` n `21`; unknown avg `2.7641` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1951`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1803`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
