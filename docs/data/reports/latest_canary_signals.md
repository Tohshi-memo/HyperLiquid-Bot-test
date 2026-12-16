# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T14:07:27.446105+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.076` n `13`; crypto_alt avg `-0.1276` n `240`; crypto_major avg `-0.0321` n `8`; equity avg `0.1056` n `169`; fx avg `-0.016` n `6`; index avg `0.0124` n `27`; metal avg `-0.0405` n `21`; unknown avg `-0.2158` n `1265`
- 1h: commodity avg `0.1073` n `13`; crypto_alt avg `-0.1285` n `240`; crypto_major avg `-0.4736` n `8`; equity avg `0.013` n `169`; fx avg `0.0343` n `6`; index avg `-0.0034` n `27`; metal avg `0.0377` n `21`; unknown avg `-0.0516` n `1265`
- 4h: commodity avg `0.4666` n `13`; crypto_alt avg `0.1458` n `240`; crypto_major avg `-0.3833` n `8`; equity avg `0.7011` n `169`; fx avg `-0.1008` n `6`; index avg `0.047` n `27`; metal avg `-0.0234` n `21`; unknown avg `3.6257` n `1252`
- 24h: commodity avg `0.3907` n `13`; crypto_alt avg `-0.3807` n `240`; crypto_major avg `-2.1279` n `8`; equity avg `1.0997` n `169`; fx avg `0.0073` n `6`; index avg `-0.0145` n `27`; metal avg `-0.1987` n `21`; unknown avg `43.6787` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1443`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
