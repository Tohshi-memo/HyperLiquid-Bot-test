# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T03:52:26.355016+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0354` n `13`; crypto_alt avg `-0.0154` n `240`; crypto_major avg `0.0973` n `8`; equity avg `-0.1326` n `188`; fx avg `0.0005` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0595` n `21`; unknown avg `0.3646` n `1290`
- 1h: commodity avg `-0.0203` n `13`; crypto_alt avg `0.2755` n `240`; crypto_major avg `0.4669` n `8`; equity avg `-0.2975` n `188`; fx avg `0.0075` n `6`; index avg `-0.0236` n `27`; metal avg `-0.0446` n `21`; unknown avg `0.1312` n `1270`
- 4h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.3656` n `240`; crypto_major avg `0.6583` n `8`; equity avg `-0.6766` n `188`; fx avg `0.0347` n `6`; index avg `-0.0655` n `27`; metal avg `-0.1622` n `21`; unknown avg `1.3582` n `1260`
- 24h: commodity avg `0.2411` n `13`; crypto_alt avg `-1.6887` n `240`; crypto_major avg `-0.4551` n `8`; equity avg `-0.918` n `187`; fx avg `0.0133` n `6`; index avg `-0.0591` n `27`; metal avg `-0.3804` n `21`; unknown avg `0.6347` n `812`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
