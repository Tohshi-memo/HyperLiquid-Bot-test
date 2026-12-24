# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T10:52:57.409103+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0269` n `13`; crypto_alt avg `-0.0171` n `240`; crypto_major avg `-0.0754` n `8`; equity avg `0.0141` n `198`; fx avg `-0.0008` n `6`; index avg `0.0023` n `27`; metal avg `0.0211` n `21`; unknown avg `-0.0698` n `1368`
- 1h: commodity avg `0.0711` n `13`; crypto_alt avg `-0.1226` n `240`; crypto_major avg `-0.2259` n `8`; equity avg `-0.0031` n `198`; fx avg `0.0057` n `6`; index avg `-0.004` n `27`; metal avg `0.0004` n `21`; unknown avg `-0.0291` n `1350`
- 4h: commodity avg `-0.0439` n `13`; crypto_alt avg `1.1283` n `240`; crypto_major avg `0.9674` n `8`; equity avg `0.3992` n `198`; fx avg `-0.0093` n `6`; index avg `0.0015` n `27`; metal avg `-0.0465` n `21`; unknown avg `7.0536` n `1298`
- 24h: commodity avg `-0.3642` n `13`; crypto_alt avg `2.3094` n `240`; crypto_major avg `2.4209` n `8`; equity avg `1.7888` n `197`; fx avg `-0.0153` n `6`; index avg `0.086` n `27`; metal avg `0.6268` n `21`; unknown avg `24.4041` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
