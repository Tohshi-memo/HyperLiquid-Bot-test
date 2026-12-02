# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T19:37:37.754040+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0503` n `13`; crypto_alt avg `0.0507` n `240`; crypto_major avg `0.2618` n `8`; equity avg `0.0737` n `168`; fx avg `0.0103` n `6`; index avg `0.0017` n `27`; metal avg `-0.0063` n `21`; unknown avg `20.374` n `1265`
- 1h: commodity avg `0.1319` n `13`; crypto_alt avg `0.4107` n `240`; crypto_major avg `0.9384` n `8`; equity avg `0.3798` n `168`; fx avg `-0.0094` n `6`; index avg `0.0132` n `27`; metal avg `0.0317` n `21`; unknown avg `50.9801` n `1235`
- 4h: commodity avg `-0.0605` n `13`; crypto_alt avg `0.1545` n `240`; crypto_major avg `0.8205` n `8`; equity avg `0.9919` n `168`; fx avg `-0.0443` n `6`; index avg `0.0678` n `27`; metal avg `0.1769` n `21`; unknown avg `52.9762` n `1213`
- 24h: commodity avg `0.2339` n `13`; crypto_alt avg `-1.0036` n `240`; crypto_major avg `-0.9831` n `8`; equity avg `-0.1688` n `168`; fx avg `-0.0659` n `6`; index avg `0.0016` n `27`; metal avg `0.7642` n `21`; unknown avg `6.264` n `1096`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0527`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0501`, n `668`, weak_sample_signal
