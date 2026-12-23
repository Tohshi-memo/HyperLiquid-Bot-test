# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T05:37:38.547596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0055` n `13`; crypto_alt avg `-0.0549` n `240`; crypto_major avg `-0.013` n `8`; equity avg `-0.1671` n `188`; fx avg `0.0215` n `6`; index avg `-0.0192` n `27`; metal avg `0.0359` n `21`; unknown avg `0.0413` n `1372`
- 1h: commodity avg `-0.0313` n `13`; crypto_alt avg `-0.3512` n `240`; crypto_major avg `-0.5103` n `8`; equity avg `-0.1888` n `188`; fx avg `0.0206` n `6`; index avg `-0.0234` n `27`; metal avg `0.0269` n `21`; unknown avg `5.5597` n `1352`
- 4h: commodity avg `-0.1186` n `13`; crypto_alt avg `-0.6536` n `240`; crypto_major avg `-0.6723` n `8`; equity avg `-0.387` n `188`; fx avg `-0.029` n `6`; index avg `-0.0407` n `27`; metal avg `-0.1267` n `21`; unknown avg `7.3221` n `1338`
- 24h: commodity avg `0.5251` n `13`; crypto_alt avg `1.533` n `240`; crypto_major avg `3.0844` n `8`; equity avg `-1.6444` n `188`; fx avg `0.0069` n `6`; index avg `-0.0946` n `27`; metal avg `-0.1676` n `21`; unknown avg `5.8215` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
