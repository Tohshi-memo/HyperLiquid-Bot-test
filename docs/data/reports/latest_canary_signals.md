# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T16:22:29.544850+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.375` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.3391` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2158` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.028` n `13`; crypto_alt avg `-0.1334` n `240`; crypto_major avg `0.1858` n `8`; equity avg `-0.1595` n `169`; fx avg `0.0094` n `6`; index avg `0.0034` n `27`; metal avg `0.0298` n `21`; unknown avg `0.2044` n `1258`
- 1h: commodity avg `-0.0321` n `13`; crypto_alt avg `-0.0557` n `240`; crypto_major avg `-0.1458` n `8`; equity avg `-0.3809` n `169`; fx avg `0.045` n `6`; index avg `-0.0492` n `27`; metal avg `-0.0182` n `21`; unknown avg `0.0582` n `1244`
- 4h: commodity avg `-0.0003` n `13`; crypto_alt avg `-1.5876` n `240`; crypto_major avg `-2.3753` n `8`; equity avg `-1.9942` n `169`; fx avg `0.0861` n `6`; index avg `-0.1595` n `27`; metal avg `-0.0362` n `21`; unknown avg `0.1366` n `1244`
- 24h: commodity avg `-0.2777` n `13`; crypto_alt avg `0.233` n `240`; crypto_major avg `-2.1408` n `8`; equity avg `3.3172` n `169`; fx avg `0.1421` n `6`; index avg `0.0609` n `27`; metal avg `-0.0423` n `21`; unknown avg `12.8759` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
