# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T10:37:33.905467+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0906` n `13`; crypto_alt avg `0.0043` n `240`; crypto_major avg `-0.1365` n `8`; equity avg `-0.0148` n `206`; fx avg `-0.0009` n `6`; index avg `0.0036` n `27`; metal avg `-0.1721` n `21`; unknown avg `0.3125` n `1409`
- 1h: commodity avg `-0.0938` n `13`; crypto_alt avg `-0.0202` n `240`; crypto_major avg `-0.2775` n `8`; equity avg `-0.1501` n `206`; fx avg `-0.0003` n `6`; index avg `-0.0033` n `27`; metal avg `-0.1651` n `21`; unknown avg `0.4425` n `1383`
- 4h: commodity avg `0.0399` n `13`; crypto_alt avg `-0.1272` n `240`; crypto_major avg `-0.9382` n `8`; equity avg `-0.3737` n `206`; fx avg `0.0188` n `6`; index avg `-0.0519` n `27`; metal avg `0.0097` n `21`; unknown avg `1.2833` n `1326`
- 24h: commodity avg `-0.3991` n `13`; crypto_alt avg `1.6977` n `240`; crypto_major avg `0.6037` n `8`; equity avg `1.5306` n `206`; fx avg `-0.114` n `6`; index avg `0.1582` n `27`; metal avg `0.4246` n `21`; unknown avg `3.3222` n `1038`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
