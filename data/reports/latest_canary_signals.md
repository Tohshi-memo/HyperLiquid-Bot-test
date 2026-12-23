# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T07:07:37.908579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0807` n `13`; crypto_alt avg `-0.0811` n `240`; crypto_major avg `0.0768` n `8`; equity avg `0.2174` n `188`; fx avg `0.025` n `6`; index avg `0.0325` n `27`; metal avg `0.0582` n `21`; unknown avg `0.4735` n `1348`
- 1h: commodity avg `-0.1978` n `13`; crypto_alt avg `0.0973` n `240`; crypto_major avg `0.2713` n `8`; equity avg `0.1976` n `188`; fx avg `0.0239` n `6`; index avg `0.0183` n `27`; metal avg `0.0892` n `21`; unknown avg `0.354` n `1344`
- 4h: commodity avg `-0.2735` n `13`; crypto_alt avg `-0.1789` n `240`; crypto_major avg `-0.1495` n `8`; equity avg `0.1235` n `188`; fx avg `-0.0102` n `6`; index avg `0.0313` n `27`; metal avg `-0.144` n `21`; unknown avg `0.2538` n `1318`
- 24h: commodity avg `0.123` n `13`; crypto_alt avg `2.2766` n `240`; crypto_major avg `4.0327` n `8`; equity avg `-0.7635` n `188`; fx avg `0.0142` n `6`; index avg `-0.0089` n `27`; metal avg `0.0253` n `21`; unknown avg `4.626` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
