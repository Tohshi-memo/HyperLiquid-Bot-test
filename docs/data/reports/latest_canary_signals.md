# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T20:52:29.742208+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0382` n `13`; crypto_alt avg `0.0346` n `240`; crypto_major avg `-0.0296` n `8`; equity avg `0.1031` n `168`; fx avg `0.0028` n `6`; index avg `0.0057` n `27`; metal avg `0.003` n `21`; unknown avg `19.102` n `1267`
- 1h: commodity avg `-0.0153` n `13`; crypto_alt avg `0.39` n `240`; crypto_major avg `-0.0833` n `8`; equity avg `0.1087` n `168`; fx avg `0.0128` n `6`; index avg `0.0175` n `27`; metal avg `0.0472` n `21`; unknown avg `34.3225` n `1251`
- 4h: commodity avg `0.0751` n `13`; crypto_alt avg `-0.1524` n `240`; crypto_major avg `0.0401` n `8`; equity avg `0.8557` n `168`; fx avg `-0.0023` n `6`; index avg `0.0586` n `27`; metal avg `0.1971` n `21`; unknown avg `25.8833` n `1229`
- 24h: commodity avg `0.1467` n `13`; crypto_alt avg `-0.6322` n `240`; crypto_major avg `-1.1398` n `8`; equity avg `0.0109` n `168`; fx avg `-0.0646` n `6`; index avg `-0.0146` n `27`; metal avg `0.8053` n `21`; unknown avg `16.5775` n `1096`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0554`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
