# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T10:07:28.110319+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0452` n `13`; crypto_alt avg `-0.0766` n `240`; crypto_major avg `-0.0156` n `8`; equity avg `-0.1089` n `170`; fx avg `-0.0231` n `6`; index avg `-0.0129` n `27`; metal avg `0.0273` n `21`; unknown avg `0.0116` n `1260`
- 1h: commodity avg `-0.093` n `13`; crypto_alt avg `0.074` n `240`; crypto_major avg `0.188` n `8`; equity avg `0.3207` n `170`; fx avg `-0.0239` n `6`; index avg `0.0357` n `27`; metal avg `0.0503` n `21`; unknown avg `-0.008` n `1262`
- 4h: commodity avg `-0.1137` n `13`; crypto_alt avg `0.3645` n `240`; crypto_major avg `0.4141` n `8`; equity avg `0.8635` n `170`; fx avg `0.0092` n `6`; index avg `0.1051` n `27`; metal avg `0.0409` n `21`; unknown avg `137.833` n `1170`
- 24h: commodity avg `0.9449` n `13`; crypto_alt avg `2.9533` n `240`; crypto_major avg `2.5328` n `8`; equity avg `4.3309` n `170`; fx avg `-0.2015` n `6`; index avg `0.3881` n `27`; metal avg `0.5899` n `21`; unknown avg `2.1691` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0534`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0484`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
