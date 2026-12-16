# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T03:07:25.565981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0462` n `13`; crypto_alt avg `0.0266` n `240`; crypto_major avg `-0.0309` n `8`; equity avg `0.433` n `169`; fx avg `-0.0226` n `6`; index avg `0.0586` n `27`; metal avg `0.0775` n `21`; unknown avg `0.3145` n `1264`
- 1h: commodity avg `0.0003` n `13`; crypto_alt avg `0.5309` n `240`; crypto_major avg `0.4201` n `8`; equity avg `1.3488` n `169`; fx avg `-0.0544` n `6`; index avg `0.1745` n `27`; metal avg `0.187` n `21`; unknown avg `1.0779` n `1262`
- 4h: commodity avg `0.1988` n `13`; crypto_alt avg `0.7773` n `240`; crypto_major avg `-0.2115` n `8`; equity avg `0.4879` n `169`; fx avg `0.0953` n `6`; index avg `0.1129` n `27`; metal avg `-0.06` n `21`; unknown avg `2.7679` n `1238`
- 24h: commodity avg `0.0477` n `13`; crypto_alt avg `1.2615` n `240`; crypto_major avg `0.0284` n `8`; equity avg `-0.2128` n `169`; fx avg `0.215` n `6`; index avg `-0.0575` n `27`; metal avg `0.0601` n `21`; unknown avg `45.1829` n `1125`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1621`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
