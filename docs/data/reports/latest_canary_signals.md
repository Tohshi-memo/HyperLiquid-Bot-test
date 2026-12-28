# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T00:07:51.551664+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.5854` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0833` n `13`; crypto_alt avg `-0.1832` n `240`; crypto_major avg `-0.2571` n `8`; equity avg `-0.0741` n `206`; fx avg `0.0376` n `6`; index avg `-0.002` n `27`; metal avg `-0.1018` n `21`; unknown avg `-0.016` n `1331`
- 1h: commodity avg `-0.1587` n `13`; crypto_alt avg `-0.3828` n `240`; crypto_major avg `-0.5007` n `8`; equity avg `-0.2818` n `206`; fx avg `0.0275` n `6`; index avg `-0.0465` n `27`; metal avg `-0.2206` n `21`; unknown avg `0.2225` n `1331`
- 4h: commodity avg `-0.442` n `13`; crypto_alt avg `-1.6673` n `240`; crypto_major avg `-1.6412` n `8`; equity avg `-0.3515` n `206`; fx avg `0.0272` n `6`; index avg `-0.0558` n `27`; metal avg `-0.3548` n `21`; unknown avg `3.7474` n `1205`
- 24h: commodity avg `-0.4968` n `13`; crypto_alt avg `-1.4008` n `240`; crypto_major avg `-0.8055` n `8`; equity avg `-0.1866` n `206`; fx avg `0.0394` n `6`; index avg `-0.0333` n `27`; metal avg `-0.1715` n `21`; unknown avg `172.6529` n `1003`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
