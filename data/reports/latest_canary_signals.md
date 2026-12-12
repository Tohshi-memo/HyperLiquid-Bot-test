# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T04:37:24.626260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0057` n `13`; crypto_alt avg `0.0075` n `240`; crypto_major avg `0.1092` n `8`; equity avg `0.0198` n `169`; fx avg `0.0053` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0038` n `21`; unknown avg `-0.1119` n `1277`
- 1h: commodity avg `-0.0136` n `13`; crypto_alt avg `0.0692` n `240`; crypto_major avg `0.1135` n `8`; equity avg `-0.0867` n `169`; fx avg `0.0025` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0095` n `21`; unknown avg `0.1058` n `1241`
- 4h: commodity avg `-0.0891` n `13`; crypto_alt avg `0.1068` n `240`; crypto_major avg `0.3104` n `8`; equity avg `0.1363` n `169`; fx avg `0.0059` n `6`; index avg `-0.0072` n `27`; metal avg `0.0066` n `21`; unknown avg `-0.1686` n `1243`
- 24h: commodity avg `-1.1042` n `13`; crypto_alt avg `0.6266` n `240`; crypto_major avg `0.1123` n `8`; equity avg `1.7514` n `169`; fx avg `-0.0835` n `6`; index avg `0.2189` n `27`; metal avg `0.6618` n `21`; unknown avg `478.2082` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
