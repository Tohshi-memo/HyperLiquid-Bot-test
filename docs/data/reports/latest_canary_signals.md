# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T19:37:38.141152+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0196` n `13`; crypto_alt avg `0.0779` n `240`; crypto_major avg `0.0955` n `8`; equity avg `-0.0413` n `170`; fx avg `-0.0029` n `6`; index avg `0.0024` n `27`; metal avg `0.023` n `21`; unknown avg `0.0382` n `1279`
- 1h: commodity avg `-0.1706` n `13`; crypto_alt avg `-0.0697` n `240`; crypto_major avg `0.0572` n `8`; equity avg `-0.1325` n `170`; fx avg `0.0227` n `6`; index avg `-0.0092` n `27`; metal avg `-0.0384` n `21`; unknown avg `1.6891` n `1257`
- 4h: commodity avg `-0.1948` n `13`; crypto_alt avg `1.6963` n `240`; crypto_major avg `1.6671` n `8`; equity avg `1.0215` n `170`; fx avg `0.0027` n `6`; index avg `0.13` n `27`; metal avg `0.1821` n `21`; unknown avg `0.3154` n `1247`
- 24h: commodity avg `-0.0291` n `13`; crypto_alt avg `0.1657` n `240`; crypto_major avg `-0.0371` n `8`; equity avg `0.6249` n `170`; fx avg `-0.0206` n `6`; index avg `0.0816` n `27`; metal avg `-0.3408` n `21`; unknown avg `-1.6148` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
