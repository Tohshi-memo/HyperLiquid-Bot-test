# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T14:22:30.916808+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1186` n `13`; crypto_alt avg `-0.1566` n `240`; crypto_major avg `-0.2256` n `8`; equity avg `-0.0689` n `188`; fx avg `-0.0069` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0299` n `21`; unknown avg `0.5652` n `1376`
- 1h: commodity avg `-0.2187` n `13`; crypto_alt avg `-0.4995` n `240`; crypto_major avg `-0.5738` n `8`; equity avg `-0.2953` n `188`; fx avg `-0.0178` n `6`; index avg `-0.0397` n `27`; metal avg `-0.1683` n `21`; unknown avg `92.2763` n `1356`
- 4h: commodity avg `-0.1034` n `13`; crypto_alt avg `-0.5911` n `240`; crypto_major avg `-0.9167` n `8`; equity avg `-0.5803` n `188`; fx avg `-0.0576` n `6`; index avg `-0.0569` n `27`; metal avg `-0.1747` n `21`; unknown avg `72.8785` n `1340`
- 24h: commodity avg `-0.9469` n `13`; crypto_alt avg `1.5295` n `240`; crypto_major avg `1.8535` n `8`; equity avg `-0.4363` n `188`; fx avg `-0.0919` n `6`; index avg `0.0252` n `27`; metal avg `0.0841` n `21`; unknown avg `1.8885` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1658`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
