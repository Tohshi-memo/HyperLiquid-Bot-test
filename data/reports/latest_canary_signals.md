# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T04:07:34.801961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0053` n `13`; crypto_alt avg `-0.1255` n `240`; crypto_major avg `0.0166` n `8`; equity avg `-0.0307` n `169`; fx avg `0.0043` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0084` n `21`; unknown avg `1.0222` n `1252`
- 1h: commodity avg `0.0075` n `13`; crypto_alt avg `-0.4415` n `240`; crypto_major avg `-0.0801` n `8`; equity avg `-0.0194` n `169`; fx avg `-0.0103` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0138` n `21`; unknown avg `0.3549` n `1250`
- 4h: commodity avg `0.0059` n `13`; crypto_alt avg `0.3794` n `240`; crypto_major avg `0.9009` n `8`; equity avg `0.2151` n `169`; fx avg `-0.0062` n `6`; index avg `0.0176` n `27`; metal avg `0.0317` n `21`; unknown avg `1.8074` n `1256`
- 24h: commodity avg `0.0698` n `13`; crypto_alt avg `-0.5555` n `240`; crypto_major avg `0.6108` n `8`; equity avg `0.2358` n `169`; fx avg `0.0081` n `6`; index avg `0.0017` n `27`; metal avg `-0.0024` n `21`; unknown avg `110.3925` n `1097`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
