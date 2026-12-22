# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T16:07:27.633815+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0192` n `13`; crypto_alt avg `-0.1924` n `240`; crypto_major avg `-0.2793` n `8`; equity avg `-0.1913` n `188`; fx avg `0.0` n `6`; index avg `-0.0165` n `27`; metal avg `-0.055` n `21`; unknown avg `-0.1774` n `1332`
- 1h: commodity avg `0.1592` n `13`; crypto_alt avg `0.1029` n `240`; crypto_major avg `-0.1692` n `8`; equity avg `-0.036` n `188`; fx avg `-0.0254` n `6`; index avg `0.0268` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.6898` n `1332`
- 4h: commodity avg `0.3556` n `13`; crypto_alt avg `-0.2055` n `240`; crypto_major avg `-0.1621` n `8`; equity avg `-0.6008` n `188`; fx avg `-0.0196` n `6`; index avg `-0.0057` n `27`; metal avg `0.1451` n `21`; unknown avg `-0.3203` n `1330`
- 24h: commodity avg `1.016` n `13`; crypto_alt avg `-0.6397` n `240`; crypto_major avg `-0.523` n `8`; equity avg `-2.5963` n `188`; fx avg `0.0326` n `6`; index avg `-0.2171` n `27`; metal avg `-0.1887` n `21`; unknown avg `0.3537` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
