# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T02:37:26.915636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-7.5957` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.5889` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-7.5725` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-7.0187` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.07` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0475` n `13`; crypto_alt avg `-0.5375` n `240`; crypto_major avg `-0.6125` n `8`; equity avg `-0.0844` n `169`; fx avg `0.0052` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0039` n `21`; unknown avg `-0.1402` n `1270`
- 1h: commodity avg `0.0034` n `13`; crypto_alt avg `-0.011` n `240`; crypto_major avg `-0.6424` n `8`; equity avg `0.4946` n `169`; fx avg `0.0354` n `6`; index avg `0.0652` n `27`; metal avg `0.0781` n `21`; unknown avg `1.7734` n `1260`
- 4h: commodity avg `-0.1157` n `13`; crypto_alt avg `-8.1721` n `240`; crypto_major avg `-7.6882` n `8`; equity avg `-0.6695` n `169`; fx avg `0.0189` n `6`; index avg `-0.0993` n `27`; metal avg `-0.0925` n `21`; unknown avg `6.9932` n `1238`
- 24h: commodity avg `-0.8761` n `13`; crypto_alt avg `-13.2001` n `240`; crypto_major avg `-13.6202` n `8`; equity avg `-3.7446` n `169`; fx avg `0.0615` n `6`; index avg `-0.4265` n `27`; metal avg `0.5137` n `21`; unknown avg `1.12` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
