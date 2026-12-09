# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T01:07:42.616133+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.93` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0189` n `13`; crypto_alt avg `-0.3004` n `240`; crypto_major avg `-0.2971` n `8`; equity avg `-0.222` n `169`; fx avg `-0.0481` n `6`; index avg `-0.0179` n `27`; metal avg `-0.2974` n `21`; unknown avg `0.6972` n `1258`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.1358` n `240`; crypto_major avg `-0.0683` n `8`; equity avg `0.0931` n `169`; fx avg `-0.0084` n `6`; index avg `0.0369` n `27`; metal avg `-0.1398` n `21`; unknown avg `26.9839` n `1256`
- 4h: commodity avg `-0.0914` n `13`; crypto_alt avg `-0.4862` n `240`; crypto_major avg `-0.3645` n `8`; equity avg `-0.5713` n `169`; fx avg `0.013` n `6`; index avg `-0.0495` n `27`; metal avg `-0.2184` n `21`; unknown avg `-0.1462` n `1178`
- 24h: commodity avg `0.2731` n `13`; crypto_alt avg `0.7471` n `240`; crypto_major avg `0.8246` n `8`; equity avg `0.3875` n `169`; fx avg `0.1579` n `6`; index avg `0.2037` n `27`; metal avg `-0.4195` n `21`; unknown avg `0.7577` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1538`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
