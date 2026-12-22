# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T01:07:30.617363+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0178` n `13`; crypto_alt avg `-0.3937` n `240`; crypto_major avg `-0.4934` n `8`; equity avg `-0.2626` n `188`; fx avg `0.0025` n `6`; index avg `-0.0254` n `27`; metal avg `-0.0905` n `21`; unknown avg `0.2062` n `1278`
- 1h: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.4736` n `240`; crypto_major avg `-0.5139` n `8`; equity avg `-0.4941` n `188`; fx avg `-0.0021` n `6`; index avg `-0.0817` n `27`; metal avg `-0.1578` n `21`; unknown avg `-0.127` n `1276`
- 4h: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.5122` n `240`; crypto_major avg `-0.0067` n `8`; equity avg `-0.4331` n `188`; fx avg `0.0186` n `6`; index avg `-0.0654` n `27`; metal avg `-0.0671` n `21`; unknown avg `256.2294` n `1230`
- 24h: commodity avg `0.4099` n `13`; crypto_alt avg `-2.7097` n `240`; crypto_major avg `-2.1862` n `8`; equity avg `0.0026` n `187`; fx avg `-0.0237` n `6`; index avg `0.0008` n `27`; metal avg `-0.5845` n `21`; unknown avg `0.7188` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
