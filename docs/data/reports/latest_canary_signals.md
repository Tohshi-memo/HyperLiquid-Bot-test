# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T21:22:27.301625+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0155` n `13`; crypto_alt avg `-0.1169` n `240`; crypto_major avg `0.0073` n `8`; equity avg `0.0099` n `169`; fx avg `0.0032` n `6`; index avg `-0.0013` n `27`; metal avg `-0.006` n `21`; unknown avg `0.7755` n `1275`
- 1h: commodity avg `0.0157` n `13`; crypto_alt avg `-0.1747` n `240`; crypto_major avg `0.0503` n `8`; equity avg `0.0084` n `169`; fx avg `0.0053` n `6`; index avg `-0.0104` n `27`; metal avg `-0.0256` n `21`; unknown avg `-0.5107` n `1247`
- 4h: commodity avg `0.0463` n `13`; crypto_alt avg `0.1495` n `240`; crypto_major avg `0.5406` n `8`; equity avg `0.0983` n `169`; fx avg `0.0296` n `6`; index avg `0.0009` n `27`; metal avg `-0.0143` n `21`; unknown avg `1.4667` n `1221`
- 24h: commodity avg `0.0631` n `13`; crypto_alt avg `0.2113` n `240`; crypto_major avg `1.0886` n `8`; equity avg `0.2295` n `169`; fx avg `0.014` n `6`; index avg `0.0226` n `27`; metal avg `0.0047` n `21`; unknown avg `-0.5628` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1449`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
