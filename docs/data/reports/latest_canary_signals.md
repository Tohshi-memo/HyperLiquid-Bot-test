# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T05:22:31.014249+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.0848` n `240`; crypto_major avg `0.0499` n `8`; equity avg `0.0091` n `206`; fx avg `0.0011` n `6`; index avg `0.0106` n `27`; metal avg `-0.0609` n `21`; unknown avg `-0.1117` n `1406`
- 1h: commodity avg `0.0413` n `13`; crypto_alt avg `-0.0042` n `240`; crypto_major avg `-0.0852` n `8`; equity avg `0.133` n `206`; fx avg `-0.0426` n `6`; index avg `0.0295` n `27`; metal avg `-0.0508` n `21`; unknown avg `2.0` n `1378`
- 4h: commodity avg `0.1577` n `13`; crypto_alt avg `0.679` n `240`; crypto_major avg `0.1393` n `8`; equity avg `0.3457` n `206`; fx avg `-0.0701` n `6`; index avg `0.0437` n `27`; metal avg `0.0472` n `21`; unknown avg `6.3737` n `1354`
- 24h: commodity avg `-0.2956` n `13`; crypto_alt avg `0.9633` n `240`; crypto_major avg `0.6962` n `8`; equity avg `0.9929` n `206`; fx avg `-0.0622` n `6`; index avg `0.1504` n `27`; metal avg `0.1102` n `21`; unknown avg `214.9992` n `936`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
