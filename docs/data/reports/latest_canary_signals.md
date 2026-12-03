# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T13:37:31.832008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.8371` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.4145` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3064` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.7094` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0262` n `13`; crypto_alt avg `0.0213` n `240`; crypto_major avg `0.0323` n `8`; equity avg `0.1314` n `168`; fx avg `0.0078` n `6`; index avg `0.0132` n `27`; metal avg `0.0075` n `21`; unknown avg `4.1423` n `1265`
- 1h: commodity avg `-0.0969` n `13`; crypto_alt avg `1.0614` n `240`; crypto_major avg `0.761` n `8`; equity avg `0.5335` n `168`; fx avg `-0.02` n `6`; index avg `0.0555` n `27`; metal avg `0.086` n `21`; unknown avg `0.4531` n `1257`
- 4h: commodity avg `-0.1672` n `13`; crypto_alt avg `-0.3617` n `240`; crypto_major avg `-2.4736` n `8`; equity avg `-0.7642` n `168`; fx avg `-0.0106` n `6`; index avg `-0.0591` n `27`; metal avg `0.3635` n `21`; unknown avg `90.9016` n `1113`
- 24h: commodity avg `-0.5007` n `13`; crypto_alt avg `-5.3256` n `240`; crypto_major avg `-9.184` n `8`; equity avg `0.4583` n `168`; fx avg `-0.273` n `6`; index avg `0.0033` n `27`; metal avg `0.6227` n `21`; unknown avg `266.4205` n `997`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0504`, n `668`, weak_sample_signal
