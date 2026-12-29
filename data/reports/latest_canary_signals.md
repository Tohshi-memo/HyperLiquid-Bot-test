# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T22:07:29.750170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.0515` n `240`; crypto_major avg `0.1672` n `8`; equity avg `-0.0793` n `206`; fx avg `0.0103` n `6`; index avg `-0.0031` n `27`; metal avg `0.0144` n `21`; unknown avg `0.0468` n `1462`
- 1h: commodity avg `0.0118` n `13`; crypto_alt avg `0.1242` n `240`; crypto_major avg `0.1208` n `8`; equity avg `-0.1355` n `206`; fx avg `0.0047` n `6`; index avg `-0.0022` n `27`; metal avg `0.0404` n `21`; unknown avg `-0.1601` n `1448`
- 4h: commodity avg `-0.1446` n `13`; crypto_alt avg `0.1558` n `240`; crypto_major avg `0.2218` n `8`; equity avg `-0.4473` n `206`; fx avg `0.0052` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0253` n `21`; unknown avg `1.8383` n `1172`
- 24h: commodity avg `-0.9684` n `13`; crypto_alt avg `0.5126` n `240`; crypto_major avg `-1.4518` n `8`; equity avg `-1.1974` n `206`; fx avg `-0.196` n `6`; index avg `-0.1026` n `27`; metal avg `-0.1988` n `21`; unknown avg `0.572` n `1128`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1534`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
