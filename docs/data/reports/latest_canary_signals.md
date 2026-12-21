# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T11:07:34.410554+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4046` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0183` n `13`; crypto_alt avg `-0.0553` n `240`; crypto_major avg `-0.0925` n `8`; equity avg `-0.1644` n `172`; fx avg `-0.0132` n `6`; index avg `0.001` n `27`; metal avg `0.0069` n `21`; unknown avg `1.0597` n `1267`
- 1h: commodity avg `0.198` n `13`; crypto_alt avg `-0.2465` n `240`; crypto_major avg `-0.3255` n `8`; equity avg `-0.2144` n `172`; fx avg `0.0186` n `6`; index avg `0.0077` n `27`; metal avg `0.0135` n `21`; unknown avg `1.1289` n `1267`
- 4h: commodity avg `0.2372` n `13`; crypto_alt avg `-1.2237` n `240`; crypto_major avg `-1.3941` n `8`; equity avg `-0.1042` n `172`; fx avg `0.0318` n `6`; index avg `0.0105` n `27`; metal avg `-0.0415` n `21`; unknown avg `1.1781` n `1039`
- 24h: commodity avg `0.028` n `13`; crypto_alt avg `-2.7885` n `240`; crypto_major avg `-2.3585` n `8`; equity avg `1.2558` n `172`; fx avg `-0.1038` n `6`; index avg `0.1205` n `27`; metal avg `-0.0036` n `21`; unknown avg `1.3839` n `877`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
