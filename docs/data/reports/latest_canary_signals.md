# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T07:07:31.966340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.59` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0353` n `13`; crypto_alt avg `-0.0393` n `240`; crypto_major avg `-0.1408` n `8`; equity avg `0.0785` n `206`; fx avg `-0.0094` n `6`; index avg `-0.0016` n `27`; metal avg `0.0431` n `21`; unknown avg `0.1639` n `1384`
- 1h: commodity avg `-0.0149` n `13`; crypto_alt avg `0.0694` n `240`; crypto_major avg `-0.1822` n `8`; equity avg `0.0473` n `206`; fx avg `0.007` n `6`; index avg `0.0072` n `27`; metal avg `0.0518` n `21`; unknown avg `0.4738` n `1382`
- 4h: commodity avg `-0.0148` n `13`; crypto_alt avg `0.0856` n `240`; crypto_major avg `-0.091` n `8`; equity avg `0.1528` n `206`; fx avg `-0.0555` n `6`; index avg `0.0212` n `27`; metal avg `0.2054` n `21`; unknown avg `1.8795` n `1334`
- 24h: commodity avg `-0.3638` n `13`; crypto_alt avg `1.1439` n `240`; crypto_major avg `0.6454` n `8`; equity avg `1.4055` n `206`; fx avg `-0.0805` n `6`; index avg `0.1584` n `27`; metal avg `0.3337` n `21`; unknown avg `6.7888` n `930`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
