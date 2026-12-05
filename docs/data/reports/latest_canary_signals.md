# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T01:37:28.944970+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-7.7837` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-7.7779` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `7.6862` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-6.182` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2237` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.045` n `13`; crypto_alt avg `-0.7081` n `240`; crypto_major avg `-0.7178` n `8`; equity avg `-0.1223` n `169`; fx avg `0.0009` n `6`; index avg `-0.0108` n `27`; metal avg `-0.0331` n `21`; unknown avg `22.95` n `1270`
- 1h: commodity avg `-0.0782` n `13`; crypto_alt avg `-0.9295` n `240`; crypto_major avg `-1.2368` n `8`; equity avg `-0.2013` n `169`; fx avg `0.0063` n `6`; index avg `-0.0131` n `27`; metal avg `0.0035` n `21`; unknown avg `37.9295` n `1260`
- 4h: commodity avg `-0.1222` n `13`; crypto_alt avg `-9.189` n `240`; crypto_major avg `-7.9001` n `8`; equity avg `-1.7181` n `169`; fx avg `-0.013` n `6`; index avg `-0.2139` n `27`; metal avg `-0.1164` n `21`; unknown avg `167.7294` n `1220`
- 24h: commodity avg `-1.0173` n `13`; crypto_alt avg `-13.7173` n `240`; crypto_major avg `-14.0125` n `8`; equity avg `-6.0207` n `169`; fx avg `0.05` n `6`; index avg `-0.6804` n `27`; metal avg `0.0958` n `21`; unknown avg `9.9596` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1377`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
