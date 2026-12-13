# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T09:22:25.434960+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0` n `13`; crypto_alt avg `-0.0585` n `240`; crypto_major avg `0.0196` n `8`; equity avg `-0.0319` n `169`; fx avg `0.0` n `6`; index avg `0.0017` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.0647` n `1274`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.0715` n `240`; crypto_major avg `-0.2051` n `8`; equity avg `0.0342` n `169`; fx avg `-0.001` n `6`; index avg `0.0099` n `27`; metal avg `0.0084` n `21`; unknown avg `0.0315` n `1264`
- 4h: commodity avg `-0.02` n `13`; crypto_alt avg `-0.2207` n `240`; crypto_major avg `-0.1284` n `8`; equity avg `0.1166` n `169`; fx avg `-0.0089` n `6`; index avg `0.0218` n `27`; metal avg `-0.0068` n `21`; unknown avg `1.1576` n `1196`
- 24h: commodity avg `0.1866` n `13`; crypto_alt avg `0.7168` n `240`; crypto_major avg `1.2438` n `8`; equity avg `0.682` n `169`; fx avg `0.0073` n `6`; index avg `0.0558` n `27`; metal avg `0.0576` n `21`; unknown avg `111.0947` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1519`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
