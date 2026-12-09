# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T19:22:27.266545+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.82` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.4071` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3141` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-1.9525` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.3572` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0165` n `13`; crypto_alt avg `0.4605` n `240`; crypto_major avg `0.4086` n `8`; equity avg `-0.1316` n `169`; fx avg `0.0051` n `6`; index avg `-0.0042` n `27`; metal avg `0.0557` n `21`; unknown avg `-0.1223` n `1270`
- 1h: commodity avg `-0.0275` n `13`; crypto_alt avg `-0.9172` n `240`; crypto_major avg `-1.4419` n `8`; equity avg `-0.6049` n `169`; fx avg `-0.068` n `6`; index avg `-0.0847` n `27`; metal avg `-0.3519` n `21`; unknown avg `0.8796` n `1256`
- 4h: commodity avg `-0.2414` n `13`; crypto_alt avg `-2.1008` n `240`; crypto_major avg `-2.5555` n `8`; equity avg `-1.3252` n `169`; fx avg `-0.0978` n `6`; index avg `-0.1484` n `27`; metal avg `-0.603` n `21`; unknown avg `2.9118` n `1246`
- 24h: commodity avg `-0.2991` n `13`; crypto_alt avg `-1.0385` n `240`; crypto_major avg `1.6806` n `8`; equity avg `0.6028` n `169`; fx avg `0.0508` n `6`; index avg `-0.0336` n `27`; metal avg `-0.214` n `21`; unknown avg `1.1138` n `1073`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
