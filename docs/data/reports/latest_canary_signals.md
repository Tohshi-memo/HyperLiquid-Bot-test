# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T07:37:26.805585+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0246` n `13`; crypto_alt avg `0.132` n `240`; crypto_major avg `0.1092` n `8`; equity avg `0.0209` n `169`; fx avg `0.0027` n `6`; index avg `0.0037` n `27`; metal avg `-0.0072` n `21`; unknown avg `0.614` n `1274`
- 1h: commodity avg `-0.1477` n `13`; crypto_alt avg `0.2848` n `240`; crypto_major avg `0.1594` n `8`; equity avg `0.3853` n `169`; fx avg `-0.027` n `6`; index avg `0.0246` n `27`; metal avg `0.0336` n `21`; unknown avg `43.8392` n `1182`
- 4h: commodity avg `-0.1465` n `13`; crypto_alt avg `0.7495` n `240`; crypto_major avg `-0.1197` n `8`; equity avg `-0.0544` n `169`; fx avg `-0.016` n `6`; index avg `-0.0089` n `27`; metal avg `-0.079` n `21`; unknown avg `44.7041` n `1154`
- 24h: commodity avg `-0.5423` n `13`; crypto_alt avg `1.7809` n `240`; crypto_major avg `1.3639` n `8`; equity avg `2.1765` n `169`; fx avg `0.0257` n `6`; index avg `0.1201` n `27`; metal avg `-0.0344` n `21`; unknown avg `1.2315` n `992`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
