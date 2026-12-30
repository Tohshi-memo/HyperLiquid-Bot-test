# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T13:22:33.180793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0165` n `13`; crypto_alt avg `-0.0772` n `240`; crypto_major avg `-0.0824` n `8`; equity avg `-0.0215` n `206`; fx avg `0.0208` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0393` n `21`; unknown avg `0.9951` n `1508`
- 1h: commodity avg `0.022` n `13`; crypto_alt avg `-0.0628` n `240`; crypto_major avg `-0.0585` n `8`; equity avg `0.0614` n `206`; fx avg `0.0056` n `6`; index avg `0.0034` n `27`; metal avg `-0.038` n `21`; unknown avg `0.2342` n `1482`
- 4h: commodity avg `0.0675` n `13`; crypto_alt avg `0.271` n `240`; crypto_major avg `0.131` n `8`; equity avg `0.2771` n `206`; fx avg `0.0035` n `6`; index avg `0.0411` n `27`; metal avg `-0.2448` n `21`; unknown avg `1.2352` n `1466`
- 24h: commodity avg `-0.6028` n `13`; crypto_alt avg `1.662` n `240`; crypto_major avg `0.2159` n `8`; equity avg `-0.6623` n `206`; fx avg `-0.1921` n `6`; index avg `-0.0208` n `27`; metal avg `-0.766` n `21`; unknown avg `1.2346` n `1072`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1686`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1586`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
