# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T16:52:35.586561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1321` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.0408` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9655` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0474` n `13`; crypto_alt avg `-0.2133` n `240`; crypto_major avg `-0.1958` n `8`; equity avg `0.3789` n `169`; fx avg `0.0064` n `6`; index avg `0.0244` n `27`; metal avg `-0.0337` n `21`; unknown avg `39.4297` n `1272`
- 1h: commodity avg `0.057` n `13`; crypto_alt avg `-0.4517` n `240`; crypto_major avg `-0.3115` n `8`; equity avg `-0.0855` n `169`; fx avg `0.0077` n `6`; index avg `-0.0156` n `27`; metal avg `-0.015` n `21`; unknown avg `0.6502` n `1242`
- 4h: commodity avg `0.0285` n `13`; crypto_alt avg `-1.5206` n `240`; crypto_major avg `-2.1036` n `8`; equity avg `-1.6315` n `169`; fx avg `0.0868` n `6`; index avg `-0.1381` n `27`; metal avg `-0.0628` n `21`; unknown avg `0.1186` n `1240`
- 24h: commodity avg `-0.1264` n `13`; crypto_alt avg `0.834` n `240`; crypto_major avg `-1.4874` n `8`; equity avg `3.7054` n `169`; fx avg `0.14` n `6`; index avg `0.0621` n `27`; metal avg `-0.065` n `21`; unknown avg `10.144` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
