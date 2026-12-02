# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T19:52:39.356824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0483` n `13`; crypto_alt avg `-0.1165` n `240`; crypto_major avg `-0.0245` n `8`; equity avg `0.0225` n `168`; fx avg `-0.0037` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0123` n `21`; unknown avg `1.0855` n `1267`
- 1h: commodity avg `-0.1733` n `13`; crypto_alt avg `0.1485` n `240`; crypto_major avg `0.7254` n `8`; equity avg `0.208` n `168`; fx avg `-0.0043` n `6`; index avg `-0.0021` n `27`; metal avg `0.0267` n `21`; unknown avg `2.4279` n `1261`
- 4h: commodity avg `-0.0307` n `13`; crypto_alt avg `0.1075` n `240`; crypto_major avg `0.7625` n `8`; equity avg `1.0469` n `168`; fx avg `-0.0529` n `6`; index avg `0.0648` n `27`; metal avg `0.1435` n `21`; unknown avg `4.4561` n `1215`
- 24h: commodity avg `0.1858` n `13`; crypto_alt avg `-0.9898` n `240`; crypto_major avg `-0.9063` n `8`; equity avg `-0.1788` n `168`; fx avg `-0.0771` n `6`; index avg `-0.0136` n `27`; metal avg `0.7252` n `21`; unknown avg `5.6079` n `1096`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
