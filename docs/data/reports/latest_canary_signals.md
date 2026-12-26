# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T13:51:22.148490+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.0382` n `240`; crypto_major avg `-0.0454` n `8`; equity avg `-0.0116` n `198`; fx avg `-0.0001` n `6`; index avg `0.0003` n `27`; metal avg `0.0009` n `21`; unknown avg `0.1928` n `1374`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `0.3511` n `240`; crypto_major avg `0.3463` n `8`; equity avg `0.0384` n `198`; fx avg `0.0148` n `6`; index avg `0.0043` n `27`; metal avg `0.007` n `21`; unknown avg `0.1976` n `1356`
- 4h: commodity avg `0.0027` n `13`; crypto_alt avg `0.2394` n `240`; crypto_major avg `0.6815` n `8`; equity avg `0.0912` n `198`; fx avg `0.015` n `6`; index avg `0.0041` n `27`; metal avg `0.0145` n `21`; unknown avg `13.1082` n `1344`
- 24h: commodity avg `-0.1979` n `13`; crypto_alt avg `-0.5885` n `240`; crypto_major avg `-0.9418` n `8`; equity avg `-0.1349` n `198`; fx avg `0.0515` n `6`; index avg `-0.015` n `27`; metal avg `0.0276` n `21`; unknown avg `163.8497` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
