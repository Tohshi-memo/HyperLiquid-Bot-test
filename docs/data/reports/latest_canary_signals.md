# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T10:37:31.665736+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.2806` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.0461` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.9705` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.1336` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0821` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.039` n `13`; crypto_alt avg `-0.3369` n `240`; crypto_major avg `-0.5988` n `8`; equity avg `-0.1335` n `168`; fx avg `0.0022` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0157` n `21`; unknown avg `44.0469` n `1253`
- 1h: commodity avg `-0.0204` n `13`; crypto_alt avg `-0.8354` n `240`; crypto_major avg `-1.0715` n `8`; equity avg `-0.1492` n `168`; fx avg `0.0187` n `6`; index avg `0.0106` n `27`; metal avg `0.2957` n `21`; unknown avg `228.7506` n `1125`
- 4h: commodity avg `-0.1737` n `13`; crypto_alt avg `-3.2038` n `240`; crypto_major avg `-4.1442` n `8`; equity avg `-1.0106` n `168`; fx avg `-0.0249` n `6`; index avg `-0.0981` n `27`; metal avg `0.1364` n `21`; unknown avg `238.3747` n `1087`
- 24h: commodity avg `-0.5348` n `13`; crypto_alt avg `-5.1934` n `240`; crypto_major avg `-7.5034` n `8`; equity avg `2.1438` n `168`; fx avg `-0.2714` n `6`; index avg `0.1723` n `27`; metal avg `1.043` n `21`; unknown avg `182.2398` n `943`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0564`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
