# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T03:43:16.869027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0219` n `13`; crypto_alt avg `-0.1272` n `240`; crypto_major avg `-0.3421` n `8`; equity avg `-0.0785` n `170`; fx avg `0.0073` n `6`; index avg `-0.0241` n `27`; metal avg `0.0295` n `21`; unknown avg `4.4144` n `1281`
- 1h: commodity avg `-0.0771` n `13`; crypto_alt avg `0.0365` n `240`; crypto_major avg `-0.2655` n `8`; equity avg `0.5614` n `170`; fx avg `-0.0113` n `6`; index avg `0.0425` n `27`; metal avg `-0.0118` n `21`; unknown avg `1.4436` n `1267`
- 4h: commodity avg `0.1049` n `13`; crypto_alt avg `-0.2852` n `240`; crypto_major avg `-0.8748` n `8`; equity avg `0.6128` n `170`; fx avg `-0.055` n `6`; index avg `0.0185` n `27`; metal avg `-0.1384` n `21`; unknown avg `0.9288` n `1233`
- 24h: commodity avg `0.0433` n `13`; crypto_alt avg `-1.7558` n `240`; crypto_major avg `-1.0096` n `8`; equity avg `0.5916` n `170`; fx avg `-0.0995` n `6`; index avg `0.0461` n `27`; metal avg `0.0728` n `21`; unknown avg `1.2807` n `982`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
