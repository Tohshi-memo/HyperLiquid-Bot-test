# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T14:07:30.970539+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.109` n `13`; crypto_alt avg `0.0426` n `240`; crypto_major avg `0.267` n `8`; equity avg `0.1246` n `188`; fx avg `-0.0057` n `6`; index avg `0.0081` n `27`; metal avg `0.0334` n `21`; unknown avg `-0.0579` n `1354`
- 1h: commodity avg `-0.045` n `13`; crypto_alt avg `-0.5542` n `240`; crypto_major avg `-0.6326` n `8`; equity avg `-0.3835` n `188`; fx avg `-0.0086` n `6`; index avg `-0.0482` n `27`; metal avg `-0.1463` n `21`; unknown avg `93.6688` n `1356`
- 4h: commodity avg `-0.034` n `13`; crypto_alt avg `-0.502` n `240`; crypto_major avg `-0.593` n `8`; equity avg `-0.4032` n `188`; fx avg `-0.0484` n `6`; index avg `-0.0411` n `27`; metal avg `-0.132` n `21`; unknown avg `71.2009` n `1342`
- 24h: commodity avg `-0.8136` n `13`; crypto_alt avg `1.7048` n `240`; crypto_major avg `1.9919` n `8`; equity avg `-0.3366` n `188`; fx avg `-0.0831` n `6`; index avg `0.0473` n `27`; metal avg `0.1569` n `21`; unknown avg `1.7804` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1566`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
