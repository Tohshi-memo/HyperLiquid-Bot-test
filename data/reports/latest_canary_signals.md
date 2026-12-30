# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T02:22:33.117012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0158` n `13`; crypto_alt avg `0.1805` n `240`; crypto_major avg `0.1965` n `8`; equity avg `0.1042` n `206`; fx avg `-0.0065` n `6`; index avg `-0.0001` n `27`; metal avg `0.0546` n `21`; unknown avg `0.0417` n `1504`
- 1h: commodity avg `-0.0327` n `13`; crypto_alt avg `-0.1065` n `240`; crypto_major avg `0.1244` n `8`; equity avg `0.1901` n `206`; fx avg `0.0307` n `6`; index avg `0.0181` n `27`; metal avg `0.1202` n `21`; unknown avg `169.7138` n `1484`
- 4h: commodity avg `-0.1527` n `13`; crypto_alt avg `-0.2348` n `240`; crypto_major avg `-0.1255` n `8`; equity avg `0.2478` n `206`; fx avg `0.0477` n `6`; index avg `0.0456` n `27`; metal avg `-0.0294` n `21`; unknown avg `1.4789` n `1434`
- 24h: commodity avg `-0.5432` n `13`; crypto_alt avg `-0.2222` n `240`; crypto_major avg `-1.7729` n `8`; equity avg `-1.0883` n `206`; fx avg `-0.0857` n `6`; index avg `-0.0629` n `27`; metal avg `-0.3164` n `21`; unknown avg `1.0134` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
