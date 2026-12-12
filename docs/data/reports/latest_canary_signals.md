# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T23:52:25.861803+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `0.1285` n `240`; crypto_major avg `0.1061` n `8`; equity avg `0.0236` n `169`; fx avg `0.0008` n `6`; index avg `0.0003` n `27`; metal avg `-0.0024` n `21`; unknown avg `-0.1298` n `1276`
- 1h: commodity avg `-0.0146` n `13`; crypto_alt avg `-0.28` n `240`; crypto_major avg `-0.6574` n `8`; equity avg `-0.1702` n `169`; fx avg `0.007` n `6`; index avg `-0.0263` n `27`; metal avg `-0.0259` n `21`; unknown avg `2.0416` n `1252`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.3674` n `240`; crypto_major avg `-0.324` n `8`; equity avg `-0.1109` n `169`; fx avg `0.009` n `6`; index avg `-0.0177` n `27`; metal avg `-0.01` n `21`; unknown avg `4.2197` n `1172`
- 24h: commodity avg `-0.0441` n `13`; crypto_alt avg `-0.8356` n `240`; crypto_major avg `0.3253` n `8`; equity avg `0.3019` n `169`; fx avg `0.0432` n `6`; index avg `-0.0122` n `27`; metal avg `0.0247` n `21`; unknown avg `108.6209` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
