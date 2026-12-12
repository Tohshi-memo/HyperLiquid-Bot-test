# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T16:07:27.023205+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `0.1329` n `240`; crypto_major avg `-0.0047` n `8`; equity avg `0.0106` n `169`; fx avg `0.0036` n `6`; index avg `0.0007` n `27`; metal avg `0.0036` n `21`; unknown avg `6.2896` n `1252`
- 1h: commodity avg `-0.0461` n `13`; crypto_alt avg `0.202` n `240`; crypto_major avg `0.0046` n `8`; equity avg `-0.0056` n `169`; fx avg `0.0059` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0023` n `21`; unknown avg `257.8072` n `1250`
- 4h: commodity avg `0.0632` n `13`; crypto_alt avg `0.4187` n `240`; crypto_major avg `0.49` n `8`; equity avg `0.1781` n `169`; fx avg `0.015` n `6`; index avg `0.0053` n `27`; metal avg `0.0214` n `21`; unknown avg `158.7605` n `1259`
- 24h: commodity avg `-0.2697` n `13`; crypto_alt avg `0.3326` n `240`; crypto_major avg `2.4338` n `8`; equity avg `0.5849` n `169`; fx avg `-0.0313` n `6`; index avg `0.0346` n `27`; metal avg `0.3535` n `21`; unknown avg `1.7649` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1651`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1501`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
