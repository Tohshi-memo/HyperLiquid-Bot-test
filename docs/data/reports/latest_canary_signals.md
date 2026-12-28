# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T16:52:50.773269+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.33` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.001` n `13`; crypto_alt avg `0.1849` n `240`; crypto_major avg `0.2664` n `8`; equity avg `0.1094` n `206`; fx avg `-0.012` n `6`; index avg `0.0138` n `27`; metal avg `0.03` n `21`; unknown avg `0.4916` n `1372`
- 1h: commodity avg `-0.0562` n `13`; crypto_alt avg `-0.373` n `240`; crypto_major avg `-0.0867` n `8`; equity avg `0.1047` n `206`; fx avg `-0.0242` n `6`; index avg `0.0179` n `27`; metal avg `-0.0336` n `21`; unknown avg `1.6125` n `1298`
- 4h: commodity avg `-0.5481` n `13`; crypto_alt avg `-0.4328` n `240`; crypto_major avg `0.0918` n `8`; equity avg `0.6549` n `206`; fx avg `-0.0577` n `6`; index avg `0.0691` n `27`; metal avg `-0.0567` n `21`; unknown avg `0.1495` n `1296`
- 24h: commodity avg `-0.9667` n `13`; crypto_alt avg `-3.7065` n `240`; crypto_major avg `-2.6166` n `8`; equity avg `-1.6698` n `206`; fx avg `0.0547` n `6`; index avg `-0.087` n `27`; metal avg `-0.5046` n `21`; unknown avg `1.9064` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1842`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
