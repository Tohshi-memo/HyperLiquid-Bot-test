# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T21:52:32.694272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1047` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0042` n `13`; crypto_alt avg `-0.0678` n `240`; crypto_major avg `-0.1874` n `8`; equity avg `-0.0654` n `168`; fx avg `-0.0037` n `6`; index avg `-0.0117` n `27`; metal avg `0.0072` n `21`; unknown avg `4.7556` n `1267`
- 1h: commodity avg `0.0607` n `13`; crypto_alt avg `-0.8745` n `240`; crypto_major avg `-1.1618` n `8`; equity avg `-0.7512` n `168`; fx avg `-0.0156` n `6`; index avg `-0.0571` n `27`; metal avg `-0.0705` n `21`; unknown avg `4.0208` n `1193`
- 4h: commodity avg `0.1143` n `13`; crypto_alt avg `-0.7178` n `240`; crypto_major avg `-0.757` n `8`; equity avg `-0.5377` n `168`; fx avg `-0.0037` n `6`; index avg `-0.0596` n `27`; metal avg `0.0554` n `21`; unknown avg `191.124` n `1171`
- 24h: commodity avg `0.1859` n `13`; crypto_alt avg `-1.0174` n `240`; crypto_major avg `-1.7926` n `8`; equity avg `-0.183` n `168`; fx avg `-0.0629` n `6`; index avg `-0.034` n `27`; metal avg `0.7987` n `21`; unknown avg `162.4576` n `1062`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0467`, n `668`, weak_sample_signal
