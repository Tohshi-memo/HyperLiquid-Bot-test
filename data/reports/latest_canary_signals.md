# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T07:22:29.965174+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.0614` n `240`; crypto_major avg `0.0467` n `8`; equity avg `-0.0111` n `206`; fx avg `-0.0053` n `6`; index avg `0.004` n `27`; metal avg `0.0099` n `21`; unknown avg `0.1304` n `1363`
- 1h: commodity avg `-0.0006` n `13`; crypto_alt avg `0.2435` n `240`; crypto_major avg `0.4449` n `8`; equity avg `0.1066` n `206`; fx avg `-0.0063` n `6`; index avg `0.0066` n `27`; metal avg `0.0076` n `21`; unknown avg `1.1965` n `1341`
- 4h: commodity avg `-0.0092` n `13`; crypto_alt avg `0.4946` n `240`; crypto_major avg `0.454` n `8`; equity avg `0.1561` n `206`; fx avg `0.0087` n `6`; index avg `0.0129` n `27`; metal avg `0.0257` n `21`; unknown avg `136.639` n `1195`
- 24h: commodity avg `-0.0965` n `13`; crypto_alt avg `-0.3102` n `240`; crypto_major avg `0.4647` n `8`; equity avg `0.484` n `203`; fx avg `-0.0217` n `6`; index avg `0.0084` n `27`; metal avg `0.0601` n `21`; unknown avg `160.0098` n `1015`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
