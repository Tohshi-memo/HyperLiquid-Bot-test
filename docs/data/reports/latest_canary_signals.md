# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T19:22:27.667102+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.0808` n `240`; crypto_major avg `0.1445` n `8`; equity avg `-0.0013` n `169`; fx avg `0.001` n `6`; index avg `-0.0001` n `27`; metal avg `0.0041` n `21`; unknown avg `0.0115` n `1268`
- 1h: commodity avg `0.0214` n `13`; crypto_alt avg `-0.0848` n `240`; crypto_major avg `0.0663` n `8`; equity avg `0.0263` n `169`; fx avg `0.0057` n `6`; index avg `0.0026` n `27`; metal avg `0.0121` n `21`; unknown avg `0.0015` n `1254`
- 4h: commodity avg `0.0281` n `13`; crypto_alt avg `-0.076` n `240`; crypto_major avg `-0.7813` n `8`; equity avg `-0.0624` n `169`; fx avg `0.0068` n `6`; index avg `-0.014` n `27`; metal avg `0.0077` n `21`; unknown avg `123.9494` n `1210`
- 24h: commodity avg `-0.1258` n `13`; crypto_alt avg `-0.0692` n `240`; crypto_major avg `1.486` n `8`; equity avg `0.6126` n `169`; fx avg `-0.0122` n `6`; index avg `-0.0063` n `27`; metal avg `0.1232` n `21`; unknown avg `0.8696` n `1069`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
