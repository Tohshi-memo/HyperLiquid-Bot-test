# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T02:07:39.138555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.51` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.3911` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0614` n `13`; crypto_alt avg `0.2756` n `240`; crypto_major avg `0.2035` n `8`; equity avg `0.2243` n `206`; fx avg `-0.0215` n `6`; index avg `0.0214` n `27`; metal avg `0.0201` n `21`; unknown avg `0.6322` n `1349`
- 1h: commodity avg `0.0538` n `13`; crypto_alt avg `-0.5532` n `240`; crypto_major avg `-0.7933` n `8`; equity avg `-0.7408` n `206`; fx avg `-0.0162` n `6`; index avg `-0.0745` n `27`; metal avg `-0.2512` n `21`; unknown avg `2.9694` n `1345`
- 4h: commodity avg `-0.4823` n `13`; crypto_alt avg `-1.5598` n `240`; crypto_major avg `-1.5377` n `8`; equity avg `-1.0945` n `206`; fx avg `0.0336` n `6`; index avg `-0.1466` n `27`; metal avg `-0.3123` n `21`; unknown avg `1.5863` n `1291`
- 24h: commodity avg `-0.5204` n `13`; crypto_alt avg `-1.5953` n `240`; crypto_major avg `-1.0472` n `8`; equity avg `-0.8845` n `206`; fx avg `0.0406` n `6`; index avg `-0.1` n `27`; metal avg `-0.2415` n `21`; unknown avg `172.0937` n `1003`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
