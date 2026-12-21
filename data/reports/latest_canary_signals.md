# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T00:22:35.275537+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5932` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.2818` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.023` n `13`; crypto_alt avg `-0.395` n `240`; crypto_major avg `-0.2672` n `8`; equity avg `-0.0592` n `170`; fx avg `-0.0009` n `6`; index avg `-0.0132` n `27`; metal avg `0.0622` n `21`; unknown avg `1.1205` n `1289`
- 1h: commodity avg `0.0308` n `13`; crypto_alt avg `-0.2156` n `240`; crypto_major avg `-0.0628` n `8`; equity avg `-0.0891` n `170`; fx avg `0.016` n `6`; index avg `-0.0229` n `27`; metal avg `0.1394` n `21`; unknown avg `0.849` n `1255`
- 4h: commodity avg `-0.0186` n `13`; crypto_alt avg `-1.554` n `240`; crypto_major avg `-1.306` n `8`; equity avg `-0.2338` n `170`; fx avg `-0.0424` n `6`; index avg `-0.0242` n `27`; metal avg `0.2872` n `21`; unknown avg `223.2657` n `1089`
- 24h: commodity avg `-0.0463` n `13`; crypto_alt avg `-2.5037` n `240`; crypto_major avg `-1.1676` n `8`; equity avg `-0.4117` n `170`; fx avg `-0.0389` n `6`; index avg `-0.0254` n `27`; metal avg `0.2908` n `21`; unknown avg `1.3935` n `1002`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
