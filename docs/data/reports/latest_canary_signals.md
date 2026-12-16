# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T11:07:37.602287+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0576` n `13`; crypto_alt avg `0.1232` n `240`; crypto_major avg `0.1135` n `8`; equity avg `0.1158` n `169`; fx avg `-0.0244` n `6`; index avg `0.0166` n `27`; metal avg `0.0335` n `21`; unknown avg `0.2323` n `1264`
- 1h: commodity avg `0.0738` n `13`; crypto_alt avg `0.3014` n `240`; crypto_major avg `0.1492` n `8`; equity avg `-0.178` n `169`; fx avg `-0.0566` n `6`; index avg `-0.0224` n `27`; metal avg `-0.0689` n `21`; unknown avg `-0.0412` n `1264`
- 4h: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.0318` n `240`; crypto_major avg `-0.0525` n `8`; equity avg `-0.0222` n `169`; fx avg `-0.0175` n `6`; index avg `0.0159` n `27`; metal avg `-0.2883` n `21`; unknown avg `0.174` n `1204`
- 24h: commodity avg `0.1838` n `13`; crypto_alt avg `0.2877` n `240`; crypto_major avg `-0.734` n `8`; equity avg `0.3619` n `169`; fx avg `0.0898` n `6`; index avg `-0.078` n `27`; metal avg `-0.4361` n `21`; unknown avg `44.3013` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1601`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1403`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1359`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
