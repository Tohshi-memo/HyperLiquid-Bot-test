# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T07:22:46.437271+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1564` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.824` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7172` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `0.3954` n `240`; crypto_major avg `0.3306` n `8`; equity avg `0.0047` n `188`; fx avg `0.0144` n `6`; index avg `0.0056` n `27`; metal avg `0.0911` n `21`; unknown avg `1.009` n `1292`
- 1h: commodity avg `0.1823` n `13`; crypto_alt avg `-0.1386` n `240`; crypto_major avg `-0.3094` n `8`; equity avg `-0.4777` n `188`; fx avg `0.0155` n `6`; index avg `-0.0485` n `27`; metal avg `-0.082` n `21`; unknown avg `-0.2283` n `1268`
- 4h: commodity avg `0.1841` n `13`; crypto_alt avg `-1.486` n `240`; crypto_major avg `-1.9723` n `8`; equity avg `-1.6992` n `188`; fx avg `0.0317` n `6`; index avg `-0.1483` n `27`; metal avg `-0.2551` n `21`; unknown avg `0.575` n `1222`
- 24h: commodity avg `0.6318` n `13`; crypto_alt avg `-3.1926` n `240`; crypto_major avg `-3.0979` n `8`; equity avg `-2.9479` n `187`; fx avg `0.0771` n `6`; index avg `-0.2493` n `27`; metal avg `-0.4623` n `21`; unknown avg `0.0373` n `794`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
