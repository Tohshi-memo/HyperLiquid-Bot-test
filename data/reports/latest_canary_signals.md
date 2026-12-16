# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T03:37:30.823109+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0119` n `13`; crypto_alt avg `0.2242` n `240`; crypto_major avg `0.1898` n `8`; equity avg `0.353` n `169`; fx avg `-0.0072` n `6`; index avg `0.0345` n `27`; metal avg `-0.0201` n `21`; unknown avg `-0.1075` n `1278`
- 1h: commodity avg `0.0532` n `13`; crypto_alt avg `0.6212` n `240`; crypto_major avg `0.6514` n `8`; equity avg `1.4268` n `169`; fx avg `-0.0592` n `6`; index avg `0.1439` n `27`; metal avg `0.0746` n `21`; unknown avg `0.3302` n `1264`
- 4h: commodity avg `0.2286` n `13`; crypto_alt avg `1.7583` n `240`; crypto_major avg `1.3039` n `8`; equity avg `1.6787` n `169`; fx avg `0.1051` n `6`; index avg `0.2406` n `27`; metal avg `-0.0023` n `21`; unknown avg `16.4205` n `1246`
- 24h: commodity avg `0.0893` n `13`; crypto_alt avg `1.6407` n `240`; crypto_major avg `0.7185` n `8`; equity avg `0.5332` n `169`; fx avg `0.1702` n `6`; index avg `0.0191` n `27`; metal avg `0.0527` n `21`; unknown avg `45.0174` n `1125`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.158`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1541`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1521`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
