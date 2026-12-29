# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T11:23:25.345234+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1952` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0153` n `13`; crypto_alt avg `0.0831` n `240`; crypto_major avg `-0.0935` n `8`; equity avg `-0.0722` n `206`; fx avg `-0.0057` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0376` n `21`; unknown avg `0.7439` n `1411`
- 1h: commodity avg `-0.1828` n `13`; crypto_alt avg `-0.4917` n `240`; crypto_major avg `-0.7498` n `8`; equity avg `-0.1414` n `206`; fx avg `0.016` n `6`; index avg `-0.0125` n `27`; metal avg `-0.2745` n `21`; unknown avg `3.0379` n `1383`
- 4h: commodity avg `-0.1487` n `13`; crypto_alt avg `-0.5153` n `240`; crypto_major avg `-1.2577` n `8`; equity avg `-0.5565` n `206`; fx avg `0.06` n `6`; index avg `-0.0625` n `27`; metal avg `-0.1118` n `21`; unknown avg `11.7546` n `1326`
- 24h: commodity avg `-0.5303` n `13`; crypto_alt avg `0.7454` n `240`; crypto_major avg `-0.4004` n `8`; equity avg `1.0876` n `206`; fx avg `-0.0795` n `6`; index avg `0.1146` n `27`; metal avg `0.304` n `21`; unknown avg `41.5843` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
