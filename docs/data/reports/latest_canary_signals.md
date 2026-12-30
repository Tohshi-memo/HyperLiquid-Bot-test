# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T15:52:32.980639+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `0.1755` n `240`; crypto_major avg `0.2973` n `8`; equity avg `0.2397` n `206`; fx avg `0.0135` n `6`; index avg `0.0177` n `27`; metal avg `0.0232` n `21`; unknown avg `11.7107` n `1510`
- 1h: commodity avg `-0.0522` n `13`; crypto_alt avg `-0.4763` n `240`; crypto_major avg `-0.5234` n `8`; equity avg `-0.5207` n `206`; fx avg `0.0264` n `6`; index avg `-0.0591` n `27`; metal avg `-0.0946` n `21`; unknown avg `8.6186` n `1480`
- 4h: commodity avg `0.0226` n `13`; crypto_alt avg `-0.1408` n `240`; crypto_major avg `-0.2838` n `8`; equity avg `-0.6956` n `206`; fx avg `0.0558` n `6`; index avg `-0.0904` n `27`; metal avg `0.1389` n `21`; unknown avg `3.4291` n `1462`
- 24h: commodity avg `-1.0144` n `13`; crypto_alt avg `2.2158` n `240`; crypto_major avg `0.2813` n `8`; equity avg `-1.1482` n `206`; fx avg `-0.1337` n `6`; index avg `-0.0899` n `27`; metal avg `-0.2664` n `21`; unknown avg `11.8574` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1562`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
