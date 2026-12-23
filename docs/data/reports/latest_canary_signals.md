# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T10:37:36.971246+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0768` n `13`; crypto_alt avg `-0.0231` n `240`; crypto_major avg `-0.131` n `8`; equity avg `-0.0048` n `188`; fx avg `-0.0135` n `6`; index avg `0.0065` n `27`; metal avg `0.0123` n `21`; unknown avg `0.254` n `1370`
- 1h: commodity avg `0.047` n `13`; crypto_alt avg `-0.1122` n `240`; crypto_major avg `-0.0389` n `8`; equity avg `0.1716` n `188`; fx avg `-0.0211` n `6`; index avg `0.0128` n `27`; metal avg `0.0009` n `21`; unknown avg `52.3147` n `1358`
- 4h: commodity avg `-0.4274` n `13`; crypto_alt avg `0.711` n `240`; crypto_major avg `0.3333` n `8`; equity avg `0.7605` n `188`; fx avg `0.0323` n `6`; index avg `0.0855` n `27`; metal avg `0.2805` n `21`; unknown avg `151.037` n `1298`
- 24h: commodity avg `-0.4116` n `13`; crypto_alt avg `1.39` n `240`; crypto_major avg `1.9529` n `8`; equity avg `-0.1199` n `188`; fx avg `-0.0217` n `6`; index avg `0.0752` n `27`; metal avg `0.2219` n `21`; unknown avg `3.5416` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0598`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
