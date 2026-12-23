# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T09:37:32.611939+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1032` n `13`; crypto_alt avg `0.0219` n `240`; crypto_major avg `-0.0922` n `8`; equity avg `-0.1248` n `188`; fx avg `-0.0011` n `6`; index avg `-0.02` n `27`; metal avg `0.0475` n `21`; unknown avg `0.4931` n `1372`
- 1h: commodity avg `-0.2875` n `13`; crypto_alt avg `0.1633` n `240`; crypto_major avg `-0.1423` n `8`; equity avg `0.1333` n `188`; fx avg `0.0259` n `6`; index avg `0.0193` n `27`; metal avg `0.1208` n `21`; unknown avg `0.2842` n `1352`
- 4h: commodity avg `-0.4906` n `13`; crypto_alt avg `0.891` n `240`; crypto_major avg `0.5279` n `8`; equity avg `0.5848` n `188`; fx avg `0.0309` n `6`; index avg `0.0694` n `27`; metal avg `0.232` n `21`; unknown avg `2.3671` n `1274`
- 24h: commodity avg `-0.4553` n `13`; crypto_alt avg `1.4591` n `240`; crypto_major avg `2.6971` n `8`; equity avg `-0.307` n `188`; fx avg `-0.0081` n `6`; index avg `0.0507` n `27`; metal avg `0.1365` n `21`; unknown avg `3.3324` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1713`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
