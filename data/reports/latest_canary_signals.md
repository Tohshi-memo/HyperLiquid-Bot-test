# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T18:37:35.630712+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.0424` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.066` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0202` n `13`; crypto_alt avg `1.0397` n `240`; crypto_major avg `1.0742` n `8`; equity avg `-0.1018` n `169`; fx avg `-0.0043` n `6`; index avg `-0.0063` n `27`; metal avg `0.0724` n `21`; unknown avg `0.9848` n `1265`
- 1h: commodity avg `0.0818` n `13`; crypto_alt avg `-0.8765` n `240`; crypto_major avg `-1.0151` n `8`; equity avg `-0.6328` n `169`; fx avg `0.0065` n `6`; index avg `-0.0461` n `27`; metal avg `0.0312` n `21`; unknown avg `129.2951` n `1253`
- 4h: commodity avg `0.2324` n `13`; crypto_alt avg `-2.1447` n `240`; crypto_major avg `-0.9347` n `8`; equity avg `1.1077` n `169`; fx avg `0.0008` n `6`; index avg `0.1313` n `27`; metal avg `-0.0304` n `21`; unknown avg `136.5851` n `1223`
- 24h: commodity avg `-0.1997` n `13`; crypto_alt avg `-3.582` n `240`; crypto_major avg `-6.0472` n `8`; equity avg `2.1791` n `169`; fx avg `-0.1814` n `6`; index avg `0.1866` n `27`; metal avg `0.5415` n `21`; unknown avg `165.7072` n `990`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.047`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0461`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0435`, n `668`, weak_sample_signal
