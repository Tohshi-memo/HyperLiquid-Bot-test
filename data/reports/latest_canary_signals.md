# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T09:22:29.086170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0388` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `0.0863` n `239`; crypto_major avg `-0.0343` n `8`; equity avg `-0.0683` n `168`; fx avg `-0.0005` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0011` n `20`; unknown avg `0.8994` n `1262`
- 1h: commodity avg `-0.0121` n `13`; crypto_alt avg `0.4029` n `239`; crypto_major avg `0.1014` n `8`; equity avg `-0.0921` n `168`; fx avg `-0.0094` n `6`; index avg `-0.0227` n `27`; metal avg `-0.0158` n `20`; unknown avg `0.1126` n `1248`
- 4h: commodity avg `-0.0614` n `13`; crypto_alt avg `-1.1431` n `239`; crypto_major avg `-1.0666` n `8`; equity avg `-0.3379` n `168`; fx avg `-0.0008` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0927` n `20`; unknown avg `1.4226` n `1208`
- 24h: commodity avg `0.0615` n `13`; crypto_alt avg `-2.848` n `239`; crypto_major avg `-1.5174` n `8`; equity avg `0.139` n `168`; fx avg `-0.0018` n `6`; index avg `0.0423` n `27`; metal avg `-0.0397` n `20`; unknown avg `281.8959` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1519`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.055`, n `668`, weak_sample_signal
