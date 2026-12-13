# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T02:07:29.134430+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0307` n `13`; crypto_alt avg `0.0781` n `240`; crypto_major avg `0.0104` n `8`; equity avg `0.0464` n `169`; fx avg `0.0009` n `6`; index avg `0.0027` n `27`; metal avg `0.0017` n `21`; unknown avg `-0.0842` n `1260`
- 1h: commodity avg `-0.008` n `13`; crypto_alt avg `-0.24` n `240`; crypto_major avg `0.0733` n `8`; equity avg `0.0896` n `169`; fx avg `0.0066` n `6`; index avg `0.0206` n `27`; metal avg `0.0085` n `21`; unknown avg `-0.0929` n `1260`
- 4h: commodity avg `-0.0666` n `13`; crypto_alt avg `0.1917` n `240`; crypto_major avg `-0.0593` n `8`; equity avg `-0.0015` n `169`; fx avg `0.0081` n `6`; index avg `0.0033` n `27`; metal avg `-0.0153` n `21`; unknown avg `1.6271` n `1240`
- 24h: commodity avg `-0.0432` n `13`; crypto_alt avg `0.0521` n `240`; crypto_major avg `0.2402` n `8`; equity avg `0.2462` n `169`; fx avg `0.0324` n `6`; index avg `-0.0043` n `27`; metal avg `0.0072` n `21`; unknown avg `109.8638` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
