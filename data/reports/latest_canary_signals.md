# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T20:07:31.874273+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0514` n `13`; crypto_alt avg `0.0741` n `240`; crypto_major avg `-0.029` n `8`; equity avg `-0.0132` n `198`; fx avg `-0.0033` n `6`; index avg `0.0001` n `27`; metal avg `0.0017` n `21`; unknown avg `7.1295` n `1344`
- 1h: commodity avg `0.0363` n `13`; crypto_alt avg `0.0855` n `240`; crypto_major avg `-0.0629` n `8`; equity avg `-0.0397` n `198`; fx avg `-0.0033` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0014` n `21`; unknown avg `10.1661` n `1346`
- 4h: commodity avg `-0.0299` n `13`; crypto_alt avg `0.3153` n `240`; crypto_major avg `0.2542` n `8`; equity avg `0.0457` n `198`; fx avg `-0.0091` n `6`; index avg `0.008` n `27`; metal avg `0.0071` n `21`; unknown avg `37.773` n `1346`
- 24h: commodity avg `0.1038` n `13`; crypto_alt avg `0.8618` n `240`; crypto_major avg `1.6564` n `8`; equity avg `-0.0642` n `198`; fx avg `-0.0394` n `6`; index avg `-0.0443` n `27`; metal avg `0.0967` n `21`; unknown avg `9.4487` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
