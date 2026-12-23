# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T21:07:56.081680+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0477` n `13`; crypto_alt avg `-0.1106` n `240`; crypto_major avg `-0.0494` n `8`; equity avg `0.2501` n `196`; fx avg `-0.0079` n `6`; index avg `0.022` n `27`; metal avg `0.0378` n `21`; unknown avg `8.9821` n `1188`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.0527` n `240`; crypto_major avg `-0.1191` n `8`; equity avg `0.4329` n `196`; fx avg `0.0037` n `6`; index avg `0.0578` n `27`; metal avg `0.1259` n `21`; unknown avg `1.1609` n `1186`
- 4h: commodity avg `-0.0569` n `13`; crypto_alt avg `0.9073` n `240`; crypto_major avg `0.9063` n `8`; equity avg `1.4402` n `196`; fx avg `-0.0012` n `6`; index avg `0.144` n `27`; metal avg `0.2292` n `21`; unknown avg `3.6912` n `1176`
- 24h: commodity avg `-0.7958` n `13`; crypto_alt avg `0.3388` n `240`; crypto_major avg `-0.7827` n `8`; equity avg `1.5605` n `194`; fx avg `-0.0682` n `6`; index avg `0.1854` n `27`; metal avg `0.384` n `21`; unknown avg `40.7014` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
