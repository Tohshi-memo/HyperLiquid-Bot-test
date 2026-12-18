# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T13:52:55.119770+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `0.0366` n `240`; crypto_major avg `-0.0708` n `8`; equity avg `-0.0971` n `170`; fx avg `-0.0039` n `6`; index avg `-0.0037` n `27`; metal avg `0.0737` n `21`; unknown avg `0.3322` n `1281`
- 1h: commodity avg `0.1537` n `13`; crypto_alt avg `-0.4073` n `240`; crypto_major avg `-0.8624` n `8`; equity avg `-0.5408` n `170`; fx avg `0.0041` n `6`; index avg `-0.034` n `27`; metal avg `-0.0097` n `21`; unknown avg `0.0321` n `1263`
- 4h: commodity avg `0.2037` n `13`; crypto_alt avg `-0.2081` n `240`; crypto_major avg `-0.4959` n `8`; equity avg `-0.2696` n `170`; fx avg `-0.0298` n `6`; index avg `-0.0176` n `27`; metal avg `0.0747` n `21`; unknown avg `0.246` n `1251`
- 24h: commodity avg `-0.0811` n `13`; crypto_alt avg `-0.2088` n `240`; crypto_major avg `-1.918` n `8`; equity avg `1.0716` n `170`; fx avg `0.0652` n `6`; index avg `0.2297` n `27`; metal avg `-0.2433` n `21`; unknown avg `280.7328` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.161`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
