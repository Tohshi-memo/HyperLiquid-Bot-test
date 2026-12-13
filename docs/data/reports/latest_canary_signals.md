# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T15:07:27.594239+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `0.1038` n `240`; crypto_major avg `0.1741` n `8`; equity avg `0.0211` n `169`; fx avg `-0.0005` n `6`; index avg `0.0079` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.3439` n `1263`
- 1h: commodity avg `0.0388` n `13`; crypto_alt avg `0.042` n `240`; crypto_major avg `0.2874` n `8`; equity avg `0.0806` n `169`; fx avg `0.0009` n `6`; index avg `0.0059` n `27`; metal avg `0.0071` n `21`; unknown avg `-0.249` n `1257`
- 4h: commodity avg `0.0347` n `13`; crypto_alt avg `0.0138` n `240`; crypto_major avg `0.3878` n `8`; equity avg `0.0683` n `169`; fx avg `0.0091` n `6`; index avg `0.008` n `27`; metal avg `0.0142` n `21`; unknown avg `190.2683` n `1216`
- 24h: commodity avg `-0.0003` n `13`; crypto_alt avg `0.5003` n `240`; crypto_major avg `0.2225` n `8`; equity avg `0.2043` n `169`; fx avg `0.0136` n `6`; index avg `0.021` n `27`; metal avg `0.0241` n `21`; unknown avg `314.3472` n `1098`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1483`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
