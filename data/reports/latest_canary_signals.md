# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T11:52:30.693091+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0274` n `13`; crypto_alt avg `-0.2113` n `240`; crypto_major avg `-0.0973` n `8`; equity avg `0.0135` n `169`; fx avg `-0.0251` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0423` n `21`; unknown avg `-0.0299` n `1280`
- 1h: commodity avg `0.1162` n `13`; crypto_alt avg `-0.1934` n `240`; crypto_major avg `0.3075` n `8`; equity avg `0.3948` n `169`; fx avg `-0.0775` n `6`; index avg `0.0344` n `27`; metal avg `0.1056` n `21`; unknown avg `4.1244` n `1266`
- 4h: commodity avg `0.0294` n `13`; crypto_alt avg `-0.9337` n `240`; crypto_major avg `-0.8067` n `8`; equity avg `0.0781` n `169`; fx avg `-0.0268` n `6`; index avg `0.0126` n `27`; metal avg `-0.2247` n `21`; unknown avg `4.0216` n `1206`
- 24h: commodity avg `0.1834` n `13`; crypto_alt avg `-0.1059` n `240`; crypto_major avg `-0.5208` n `8`; equity avg `0.8563` n `169`; fx avg `0.0276` n `6`; index avg `-0.0218` n `27`; metal avg `-0.2941` n `21`; unknown avg `43.8782` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1633`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1479`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
