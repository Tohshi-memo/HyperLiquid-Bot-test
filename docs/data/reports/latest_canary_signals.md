# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T07:07:29.962554+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0016` n `13`; crypto_alt avg `0.0419` n `240`; crypto_major avg `-0.0984` n `8`; equity avg `0.0046` n `169`; fx avg `0.0028` n `6`; index avg `0.0028` n `27`; metal avg `-0.002` n `21`; unknown avg `128.6644` n `1251`
- 1h: commodity avg `-0.0044` n `13`; crypto_alt avg `0.3231` n `240`; crypto_major avg `-0.4401` n `8`; equity avg `-0.0089` n `169`; fx avg `0.0055` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0107` n `21`; unknown avg `-0.258` n `1249`
- 4h: commodity avg `0.0111` n `13`; crypto_alt avg `-0.1746` n `240`; crypto_major avg `-0.4167` n `8`; equity avg `-0.0407` n `169`; fx avg `0.0114` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0027` n `21`; unknown avg `4.7706` n `1213`
- 24h: commodity avg `0.0508` n `13`; crypto_alt avg `-0.0833` n `240`; crypto_major avg `-0.8408` n `8`; equity avg `-0.1977` n `169`; fx avg `0.047` n `6`; index avg `-0.0901` n `27`; metal avg `-0.0301` n `21`; unknown avg `253.3367` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
